# Heimdall: A Modern Homebrew Gateway with Debian 13

This guide walks you through transforming a clean install of **Debian 13 (Trixie)** into a high-performance, secure home router and gateway.
Quick note, i do ad blocking on ipv4 level so ipv6 is killed for lan side to stop apps and devices from phoning home, port 53 gets hijacked as default unless in dns_bypass set, same with port 853 used to DoT, and offline set forces devices completely offline.

## Features
* **Bufferbloat Mitigation:** Optimized with BBR + FQ network congestion control for symmetrical fiber outside cgnat.
* **Privacy-First DNS:** DNSmasq chained to Stubby for upstream DNS-over-TLS (DoT) with built-in malware blocking.
* **Hardware Longevity:** Zram memory compression and minimized systemd journal logging to protect SSD lifespans.
* **Secure VPN Gateway:** High-performance WireGuard server pre-configured with QR code profile generation for mobile devices.

---
## Quick info
* WAN = enp2s0
* LAN = enp3s0
* WIREGUARD = wg0

---

## Step 1: Base System Optimization

### 1.1 Update & Dependencies
Log in as `root` or use `sudo` to update the core system and pull down the required routing and networking tools:

```bash
sudo apt update && sudo apt upgrade -y
```
```bash
sudo apt install htop openssh-server dnsmasq wireguard qrencode stubby bind9-dnsutils zram-tools chrony -y
```

### 1.2 SSD Write Minimization & Zram
Set up compressed RAM layout using `lz4` compression to lower SSD wear cycles.

```bash
sudo nano /etc/default/zramswap
```
Add the following layout configuration:
```ini
ALGO=lz4
PERCENT=33
PRIORITY=100
```

Create a custom sysctl optimization profile to reduce swap aggression:
```bash
sudo nano /etc/sysctl.d/99-zram-opt.conf
```
```ini
vm.page-cluster = 0
vm.swappiness = 150
```

Load the active optimizations:
```bash
sudo sysctl --load=/etc/sysctl.d/99-zram-opt.conf
```

### 1.3 Volatile System Logging (Optional)
Move standard system runtime logs into temporary volatile memory space (`tmpfs`) to further prevent disk wear:

```bash
sudo nano /etc/systemd/journald.conf
```
Uncomment or append the following keys under the `[Journal]` header:
```ini
[Journal]
Storage=volatile
RuntimeMaxUse=64M
```
Restart the logging daemon:
```bash
sudo systemctl restart systemd-journald
```

### 1.4 Enable Storage TRIM
Verify your underlying SSD trim timers are active to keep long-term operational storage performance crisp:

```bash
sudo systemctl status fstrim.timer
```
If not enabled yet then enable it
```bash
sudo systemctl enable --now fstrim.timer
```

---

## Step 2: Interface & Routing Topology

### 2.1 Identify Network Interface Cards (NICs)
Locate your exact physical WAN and LAN interface designations:
```bash
ip link
```

### 2.2 Configure Local Networking
Map out static LAN allocations and standard dynamic WAN links:
```bash
sudo nano /etc/network/interfaces
```
IPv4 only default
```ini
# The loopback network interface
auto lo
iface lo inet loopback

# WAN
auto enp2s0
# IPV4
iface enp2s0 inet dhcp
# IPV6
#iface enp2s0 inet6 auto
#    accept_ra 2

# LAN
auto enp3s0
iface enp3s0 inet static
	address 192.168.10.1
	netmask 255.255.255.0
```
IPv6 supported version
```ini
# WAN Interface
auto enp2s0
iface enp2s0 inet dhcp
# To get public ipv6 address
iface enp2s0 inet6 auto
    accept_ra 2

# LAN Interface
auto enp3s0
iface enp3s0 inet static
    address 192.168.10.1
    netmask 255.255.255.0
```
Cycle the network service stacks to activate parameters:
```bash
sudo systemctl restart networking
```

### 2.3 Kernel IP Forwarding
Instruct the Debian kernel to route traffic between interfaces dynamically:
```bash
sudo nano /etc/sysctl.d/99-ipforward.conf
```
IPv4 only default
```ini
# Enable IPv4 forward
# ipv4 forward = 1 needed for router function
net.ipv4.ip_forward = 1
# ipv6 disabled
net.ipv6.conf.all.forwarding = 0
net.ipv6.conf.default.forwarding = 0
```
IPv6 supported version
```ini
# Enable IPv4 forward
# ipv4 forward = 1 needed for router function
net.ipv4.ip_forward = 1
# ipv6 default forwarding template for router
net.ipv6.conf.all.forwarding = 1
net.ipv6.conf.default.forwarding = 1
net.ipv6.conf.default.accept_ra = 0
-net.ipv6.conf.enp2s0.accept_ra = 2
```

### 2.4 Congestion Control & Fiber Latency Tweaks
Use the correct congestion scheduler for your enviroment / setup
alongside targeted buffer parameters:

```bash
sudo nano /etc/sysctl.d/99-tcp-congestion.conf
```
Symmetric fiber with its own ipv4 address, no cgnat
```ini
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
```
Cable/Coax/DSL
```ini
net.core.default_qdisc = cake
net.ipv4.tcp_congestion_control = cubic
```
CGNAT / Shared Residential
```ini
net.core.default_qdisc = fq_codel
net.ipv4.tcp_congestion_control = cubic
```

Optimize internal queue depth allocations:
```bash
sudo nano /etc/sysctl.d/99-router-latency.conf
```
```ini
net.ipv4.tcp_low_latency = 1
net.core.netdev_max_backlog = 5000
```
Optional fiber optimization
```bash
sudo nano /etc/sysctl.d/99-router-latency-fiber-optional.conf
```
```ini
# Fiber-optimized memory spaces (Up to 32MB TCP window sizes)
net.core.rmem_max = 33554432
net.core.wmem_max = 33554432
net.ipv4.tcp_rmem = 4096 87380 33554432
net.ipv4.tcp_wmem = 4096 65536 33554432
```
Commit all core network routing states to runtime:
```bash
sudo sysctl --load=/etc/sysctl.d/99-ipforward.conf
sudo sysctl --load=/etc/sysctl.d/99-tcp-congestion.conf
sudo sysctl --load=/etc/sysctl.d/99-router-latency.conf
sudo sysctl --load=/etc/sysctl.d/99-router-latency-fiber-optional.conf
```

---

## Step 3: Firewall Construction (IPv4 & IPv6 Templates)

> [!WARNING]
> Double-check that your active LAN interface matches `enp3s0` exactly in the configuration blocks below before executing rules to avoid getting permanently locked out of SSH.

### 3.1 My current Standard: nftables (Recommended) IPv4 only as default
```bash
nano nftables.conf
```
```config
#!/usr/sbin/nft -f

# 1. Clear any existing rules for a clean, atomic reload
flush ruleset

# 2. Interface Definitions (Edit these to match your hardware)
define WAN_IF = "enp2s0"
define LAN1_IF = "enp3s0"
define VPN_IF = "wg0"

table inet filter {
    # Define your IP sets natively (Shared cleanly across filter and NAT chains)
    set offline {
        type ipv4_addr
        elements = { 192.168.10.199, 192.168.10.201, 192.168.10.202, 192.168.10.203, 192.168.10.204 }
    }

    set dns_bypass {
        type ipv4_addr
        elements = { 192.168.10.91, 192.168.10.92, 192.168.10.93 }
    }

    chain input {
        type filter hook input priority filter; policy drop;

        # Allow established and related traffic (Stateful inspection)
        ct state established,related accept

        # Drop only malformed, out-of-window, or unrecognized packets
        ct state invalid drop

        # Allow Loopback (Localhost) - handles both IPv4 and IPv6 loopback
        iif "lo" accept

        # --- IPv6 Handling, drop as default, accept needed for ipv6 ---
        # Router Advertisements & Neighbor Discovery (SLAAC / gateway discovery)
        iifname $WAN_IF ip6 nexthdr icmpv6 icmpv6 type {
            nd-router-advert,
            nd-neighbor-solicit,
            nd-neighbor-advert,
            packet-too-big,
            destination-unreachable,
            time-exceeded,
            parameter-problem
        } drop

        # Allow incoming Ping (ICMP Echo) only from the Local LAN
        iifname $LAN1_IF icmp type echo-request accept

        # Allow LAN and VPN clients access to local router services (DNS, DHCP, SSH)
        iifname $LAN1_IF accept
        iifname $VPN_IF accept

        # DHCPv6 client (if your ISP uses DHCPv6 or prefix delegation), drop default, accept needed for ipv6
        iifname $WAN_IF udp dport 546 drop

        # Allow WAN incoming connection for WireGuard handshake packets
        iifname $WAN_IF udp dport 51820 accept

        # Explicitly drop any remaining incoming traffic hitting the WAN interface (enp2s0)
        iifname $WAN_IF drop
    }

    chain forward {
        type filter hook forward priority filter; policy drop;

        # OFFLINE SET BLOCKS (Checked immediately before established connections)
        # Block offline set from sending data out to WAN (enp2s0)
        iifname $LAN1_IF oifname $WAN_IF ip saddr @offline drop

        # Block unsolicited internet traffic (enp2s0) from hitting offline set
        iifname $WAN_IF oifname $LAN1_IF ip daddr @offline drop

        # Allow established and related traffic (Stateful inspection)
        ct state established,related accept

        # Dynamically fix MTU/MSS issues for WireGuard (TCPMSS clamping)
        tcp flags & (syn|rst) == syn tcp option maxseg size set rt mtu

        # Block DoT so standard devices fall back to Port 53 (where they get hijacked to dnsmasq)
        iifname $LAN1_IF ip saddr != @dns_bypass meta l4proto { tcp, udp } th dport 853 reject

        # AUTOMATIC PORT FORWARDING FILTER
        # Securely allows any traffic that matches a DNAT rule in the prerouting chain.
        ct status dnat accept

        # IPv6 Drop and Safe Reject Rules
        ## Reject internal IPv6 traffic trying to go out to WAN so devices instantly fail over to IPv4, comment out this rule if enabling ipv6
        iifname $LAN1_IF oifname $WAN_IF meta nfproto ipv6 reject with icmpv6 type admin-prohibited

        # IPv4 Forwarding & Outbound Routing
        # Route internal traffic out to the internet
        iifname $LAN1_IF oifname $WAN_IF accept
        iifname $VPN_IF oifname $WAN_IF accept

        # Inter-LAN / Inter-VPN Local Forwarding
        iifname $LAN1_IF oifname $VPN_IF accept
        iifname $VPN_IF oifname $LAN1_IF accept

        # Global Drops (Handles all unhandled traffic, including any rogue IPv6 transit)
        iifname $WAN_IF drop

    }

    chain output {
        type nat hook prerouting priority dstnat; policy accept;
    }

    # NAT CHAINS (Integrated safely inside the family-independent 'inet' table)
    chain prerouting {
        type nat hook prerouting priority filter; policy accept;

        # Bypass DNS hijack ONLY for port 53 traffic from @dns_bypass
        iifname $LAN1_IF ip saddr @dns_bypass meta l4proto { tcp, udp } th dport 53 accept

        # For ALL other devices, redirect their Port 53 requests to local dnsmasq
		## LAN1
        iifname $LAN1_IF udp dport 53 redirect to :53
        iifname $LAN1_IF tcp dport 53 redirect to :53
		## VPN
        iifname $VPN_IF udp dport 53 redirect to :53
        iifname $VPN_IF tcp dport 53 redirect to :53

        # Redirect NTP port to local chrony ntp server on the router (applies to ALL devices)
        iifname $LAN1_IF udp dport 123 redirect to :123

        # PORT FORWARDING DNAT RULES

        # EXAMPLES
        # HOST1 (192.168.10.70)
        ## FTP
        #iifname $WAN_IF tcp dport { 990, 40000-40100 } dnat ip to 192.168.10.70
        ## MINECRAFT BEDROCK DEDICATED SERVER
        #iifname $WAN_IF tcp dport 19134 dnat ip to 192.168.10.70
        #iifname $WAN_IF udp dport { 19134, 19145-19154 } dnat ip to 192.168.10.70

        # HOST2 (192.168.10.5)
        ## SUNSHINE
        #iifname $WAN_IF tcp dport { 47984, 47989, 48010 } dnat ip to 192.168.10.5
        #iifname $WAN_IF udp dport { 47998-48000, 48002, 48010 } dnat ip to 192.168.10.5
        ## XBOX APP PORTFORWARD
        #iifname $WAN_IF tcp dport 3074 dnat ip to 192.168.10.5
        #iifname $WAN_IF udp dport 3074 dnat ip to 192.168.10.5

        # XBOX CONSOLE (192.168.10.93)
        ## ALTERNATE ONLINE PORT
        #iifname $WAN_IF tcp dport 50589 dnat ip to 192.168.10.93
        #iifname $WAN_IF udp dport 50589 dnat ip to 192.168.10.93
    }

    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;

        # NAT/Masquerade local IPv4 traffic into the WAN interface IP
        meta nfproto ipv4 oifname $WAN_IF masquerade
    }
}

```
### 3.2 Quick info about config
IPV6 only allowed for wan and router, blocked for lan.  
Drop everything incoming by default unless rule is defined like port forwarding.  
offline set is meant for older devices that need no internet or internet trying to talk to them,
like older access points, managed switches, old avr and such.  
dns_bypass is for devices that might need other dns resolvers like a gaming console if you use a  
massive ad blocking file that blocks microsoft servers that handle achievement tracking and such.  
DNS, port 853 is dropped unless in dns_bypass set, port 53 is hijacked and pointing to dnsmasq.  
Portforwarding example is left to show how to forward ports, ranges and protocol to ip / host.  

### 3.3 apply default firewall template
#### check config, make sure wan and lan eth matches yours
```bash
sudo nft --check --file nftables.conf
```
#### copy and apply strict permissions just incase
```bash
sudo cp nftables.conf /etc/nftables.conf
sudo chown root:root /etc/nftables.conf
sudo chmod 600 /etc/nftables.conf
```
#### enable service, start and status
```bash
sudo systemctl enable nftables.service
sudo systemctl restart nftables.service
sudo systemctl status nftables.service
```
#### now lets check if the firewall rules are active
```bash
sudo nft list ruleset
```

<details>
	    <summary>Click here to view how the ruleset should look like</summary>

```text
table inet filter {
	set offline {
		type ipv4_addr
		elements = { 192.168.10.201, 192.168.10.202, 192.168.10.203, 192.168.10.204 }
	}

	set dns_bypass {
		type ipv4_addr
		elements = { 192.168.10.91, 192.168.10.92, 192.168.10.93, 192.168.10.99 }
	}

	chain input {
		type filter hook input priority filter; policy drop;
		ct state established,related accept
		iif "lo" accept
		ip6 nexthdr ipv6-icmp accept
		iif "enp3s0" icmp type echo-request accept
		iif "enp3s0" accept
		iifname "wg0" accept
		iif "enp2s0" udp dport 51820 accept
		iif "enp2s0" drop
	}

	chain forward {
		type filter hook forward priority filter; policy drop;
		ct state established,related accept
		iif "enp3s0" oif "enp2s0" ip saddr @offline drop
		iif "enp2s0" oif "enp3s0" ip daddr @offline drop
		iif "enp3s0" ip saddr != @dns_bypass tcp dport 853 drop
		iif "enp3s0" ip saddr != @dns_bypass udp dport 853 drop
		ct status dnat accept
		iif "enp3s0" oif "enp2s0" accept
		iifname "wg0" oif "enp2s0" accept
		iif "enp3s0" oifname "wg0" accept
		iifname "wg0" oif "enp3s0" accept
		tcp flags & (syn | rst) == syn tcp option maxseg size set rt mtu
		iif "enp2s0" drop
		iif "enp3s0" oif "enp2s0" reject with icmpv6 admin-prohibited
	}

	chain output {
		type filter hook output priority filter; policy accept;
	}

	chain prerouting {
		type nat hook prerouting priority dstnat; policy accept;
		iif "enp3s0" ip saddr @dns_bypass accept
		iif "enp3s0" udp dport 53 redirect to :53
		iif "enp3s0" tcp dport 53 redirect to :53
	}

	chain postrouting {
		type nat hook postrouting priority srcnat; policy accept;
		oif "enp2s0" masquerade
	}
}

```
</details>


<details>
    <summary>Click here to view the legacy IPTables setup (Deprecated)</summary>

```bash
sudo apt install iptables-persistent -y
```
### 3. Firewall Construction (IPv4 & IPv6 Templates)

#### 3.1 IPv4 Filter Set (`rules.v4`)
```bash
nano rules.v4
```
```text
*mangle
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
COMMIT
*filter
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -i enp3s0 -j ACCEPT
-A INPUT -i wg0 -j ACCEPT
-A INPUT -i enp2s0 -p udp -m udp --dport 51820 -j ACCEPT
-A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i enp3s0 -o enp2s0 -j ACCEPT
-A FORWARD -i wg0 -o enp2s0 -j ACCEPT
-A FORWARD -i enp3s0 -o wg0 -j ACCEPT
-A FORWARD -i wg0 -o enp3s0 -j ACCEPT
-A FORWARD -p tcp -m tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
COMMIT
*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -o enp2s0 -j MASQUERADE
COMMIT
```

#### 3.2 IPv6 Filter Set (`rules.v6`)
```bash
nano rules.v6
```
```text
*filter
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -i enp3s0 -p ipv6-icmp -j ACCEPT
-A INPUT -i wg0 -p ipv6-icmp -j ACCEPT
-A INPUT -i enp2s0 -p ipv6-icmp -m icmp6 --icmpv6-type 2 -j ACCEPT
-A INPUT -i enp2s0 -p ipv6-icmp -m icmp6 --icmpv6-type 3 -j ACCEPT
-A INPUT -i enp2s0 -p ipv6-icmp -m icmp6 --icmpv6-type 4 -j ACCEPT
-A INPUT -p ipv6-icmp -m icmp6 --icmpv6-type 128 -j ACCEPT
-A INPUT -i enp2s0 -j DROP
-A FORWARD -i enp3s0 -p ipv6-icmp -j ACCEPT
-A FORWARD -i enp3s0 -o enp2s0 -j REJECT --reject-with icmp6-adm-prohibited
-A FORWARD -i wg0 -o enp2s0 -j REJECT --reject-with icmp6-adm-prohibited
-A FORWARD -i enp2s0 -j DROP
COMMIT
```

#### 3.3 Commit Rules System-Wide
Restore the local target files straight into operating memory, then use `netfilter-persistent` to auto-commit them permanently across reboots:
```bash
sudo iptables-restore < rules.v4
sudo ip6tables-restore < rules.v6
sudo netfilter-persistent save
```
</details>

---


## Step 4: Encrypted DNS Stacking (Stubby + DNSmasq)

### 4.1 Deploy Stubby DoT Configurations
Overwrite your default configuration layout with an isolated localhost-bound DNS-over-TLS query profile utilizing secure Cloudflare upstream targets:

```bash
sudo nano /etc/stubby/stubby.yml
```
```yaml
resolution_type: GETDNS_RESOLUTION_STUB
dns_transport_list:
  - GETDNS_TRANSPORT_TLS
tls_authentication: GETDNS_AUTHENTICATION_REQUIRED
tls_query_padding_blocksize: 128
edns_client_subnet_private : 1
round_robin_upstreams: 0
idle_timeout: 9000
timeout: 500

listen_addresses:
  - 127.0.0.1@5353

upstream_recursive_servers:

# PRIMARY: Quad9 Malware Filtering & DNSSEC
  - address_data: 9.9.9.9
    tls_auth_name: "dns.quad9.net"
  - address_data: 149.112.112.112
    tls_auth_name: "dns.quad9.net"

# FALLBACK: Cloudflare (Malware Blocking Only)
  - address_data: 1.1.1.2
    tls_auth_name: "security.cloudflare-dns.com"
  - address_data: 1.0.0.2
    tls_auth_name: "security.cloudflare-dns.com"
```
```bash
sudo systemctl enable --now stubby
dig @127.0.0.1 -p 5353 google.com
```

### 4.2 Configure DNSmasq Local Resolver
Tie local client caching directly into the background cryptographic Stubby listener loop:
Copy your own adblocking hosts file to /etc/hosts_adblocking,
if you dont have one use touch command to set a dummy file that can be replaced later

```bash
sudo nano /etc/dnsmasq.conf
```
```ini
# Configuration file for dnsmasq.

# --- Interface & Binding ---
except-interface=enp2s0
listen-address=::1,127.0.0.1,192.168.10.1,10.8.0.1

# --- Local Domain & Privacy ---
#Dnsmasq uses the last domain= line in the file as the default to hand out to DHCP clients. If you want your devices to default to .odin, make sure domain=odin is the last one mentioned.
# --- Multiple Local Domains ---
domain=asgard
local=/asgard/

# --- Hostname Logic ---
# Adds .lan or .odin to short names from /etc/hosts
expand-hosts
# Don't forward "naked" hostnames to the internet
domain-needed
# Don't forward reverse-lookups for private IPs
bogus-priv

# Stop reading /etc/resolv.conf if you are using manual servers below
no-resolv

# --- DHCP ---
dhcp-range=192.168.10.120,192.168.10.180,255.255.255.0,12h
dhcp-option=option:router,192.168.10.1
dhcp-option=option:dns-server,192.168.10.1
dhcp-option=option:ntp-server,192.168.10.1
dhcp-authoritative

# --- Ad-Blocking & Caching ---
# Move your blocklist here
addn-hosts=/etc/hosts_adblocking
cache-size=30000

# --- Stubby for DOT ---
server=127.0.0.1#5353
server=::1#5353

# --- ipv6 filter ---
filter-AAAA
```
```bash
sudo touch /etc/hosts_adblocking
sudo systemctl enable --now dnsmasq
```
#### DNSmasq DHCP and static addresses and hostnames
```bash
sudo nano /etc/dnsmasq.d/static_hosts.conf
```
```config
dhcp-host=a1:a1:a1:1b:1b:ab,192.168.10.91,XBOXONES
dhcp-host=00:00:01:00:00:00,192.168.10.92,XBOXONE
dhcp-host=a0:a0:a0:1a:1a:ab,192.168.10.93,XBOXSERIESS
dhcp-host=5c:b9:00:00:00:00,192.168.10.199,HPPRINTER

```
Replace my dummy mac addresses with your own, but use : as in how my dummy macs are presented,
then the local ip address you want it to always have, and lastly hostname to make it easy to see and connect too.

Now we need to make sure same hostnames are in our local hosts file that handle local lan adressing
```bash
sudo nano /etc/hosts
```
Copy below or replicate with your own static set ip's and hostnames like in my examples
Local hosts is what interest us, just go below the written lines in your hosts file and create a #local hosts
if it doesn't exists and write the IP and HOSTNAME beneath it.
```config
# Local hosts
192.168.10.91 XBOXONES
192.168.10.92 XBOXONE
192.168.10.93 XBOXSERIESS
192.168.10.199 HPPRINTER
```
---

## Step 5: Chrony NTP server Integration
### Enable chrony
```bash
sudo systemctl enable --now chrony
```
### Make it so chrony only listen to our local lan
```bash
sudo nano /etc/chrony/chrony.conf
```
Add the two lines below at the bottom or start of the config, commented line and config line
```bash
# Permit only your internal subnet(s) to query the server
allow 192.168.10.0/24
```
### Now we need to restart chrony and check its setup to work on boot
```bash
sudo systemctl restart chrony
sudo systemctl is-enabled chrony && sudo systemctl is-active chrony
```
### Chrony NTP server is already announced through dnsmasq and port 123 redirected.
### Now we can check client usage
```bash
sudo chronyc clients
```
#### Should look like this
```text
Hostname                      NTP   Drop Int IntL Last     Cmd   Drop Int  Last
===============================================================================
server.ap.asgard                1      0   -   -   21m       0      0   -     -
2ndfloor.ap.asgard             22      0   6   -    24       0      0   -     -
vanntank.ap.asgard              4      0   4   -   819       0      0   -     -
tvstue.ap.asgard               42      0   7   -   106       0      0   -     -
```
### Set local timezone
```bash
sudo timedatectl set-timezone Europe/Oslo
```
### Check current time
```bash
timedatectl
```
### Test chrony ntp server from another linux host with chrony
#### Without timeout
```bash
chronyd -Q 'server 192.168.10.1 iburst'
```
#### With timeout
```bash
chronyd -Q -t 10 'server 192.168.10.1 iburst'
```

## Step 6: WireGuard Endpoint Integration

### 6.1 Key Generation
```bash
sudo mkdir -p /etc/wireguard && sudo -i
cd /etc/wireguard
cd /root
umask 077

# Server
wg genkey | tee server_private.key | wg pubkey > server_public.key

# Clients key pairs
wg genkey | tee phone_private.key | wg pubkey > phone_public.key
wg genkey | tee tablet_private.key | wg pubkey > tablet_public.key
wg genkey | tee laptop_private.key | wg pubkey > laptop_public.key

# Clients preshared keys
wg genpsk > phone_psk.key
wg genpsk > tablet_psk.key
wg genpsk > laptop_psk.key

# Just to really make sure correct permissions are set for keys
chmod 600 *.key
```

#### 6.1.1 Making new keys later on
use sudo -i and then umask 077 before generating any new keys
```bash
sudo -i
umask 077
```

### 6.2 Server Interface Assignment (`wg0.conf`)
```bash
nano /etc/wireguard/wg0.conf
```
```ini
[Interface]
PrivateKey = <PASTE_CONTENTS_OF_server_private.key>
Address = 10.8.0.1/24
ListenPort = 51820
[Peer]
PublicKey = <PASTE_CONTENTS_OF_phone_public.key>
PresharedKey = <PASTE_CONTENTS_OF_phone_psk.key>
AllowedIPs = 10.8.0.2/32
[Peer]
PublicKey = <PASTE_CONTENTS_OF_tablet_public.key>
PresharedKey = <PASTE_CONTENTS_OF_tablet_psk.key>
AllowedIPs = 10.8.0.3/32
[Peer]
PublicKey = <PASTE_CONTENTS_OF_laptop_public.key>
PresharedKey = <PASTE_CONTENTS_OF_laptop_psk.key>
AllowedIPs = 10.8.0.4/32
```
```bash
exit
sudo systemctl enable --now wg-quick@wg0
```
### 6.3 Mobile Device Onboarding (QR Deploy)
Construct local peer file structures matching individual hardware profiles (e.g., phone.conf):
```ini
[Interface]
PrivateKey = <PASTE_CONTENTS_OF_phone_private.key>
Address = 10.8.0.2/24
DNS = 10.8.0.1
[Peer]
PublicKey = <PASTE_CONTENTS_OF_server_public.key>
PresharedKey = <PASTE_CONTENTS_OF_phone_psk.key>
Endpoint = <PUBLIC_WAN_IP_OR_DDNS>:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```
### 6.4 Get keys
Name of the key file will be listed above the key using command below, making it easy to see keys and key names.
```bash
sudo -i
head -n 1 *.key
exit
```
Render an administrative, inline terminal deployment link profile for rapid QR capture over the air:
```bash
qrencode -t ansiutf8 < phone.conf
```
---

## 📄 License

This project is open-source and licensed under the **MIT License**. Feel free to use, modify, and distribute it as you see fit. See the accompanying `LICENSE` file for full legal details.

