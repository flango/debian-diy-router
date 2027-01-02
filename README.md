# Heimdall: A Modern Homebrew Gateway with Debian 13

This guide walks you through transforming a clean install of **Debian 13 (Trixie)** into a high-performance, secure home router and gateway.
Quick note, i do ad blocking on ipv4 level so ipv6 is killed for lan side to stop apps and devices from phoning home, port 53 gets hijacked as default unless in dns_bypass set, same with port 853 used to DoT, and offline set forces devices completely offline.

## Features
* **Bufferbloat Mitigation:** Optimized with BBR + FQ network congestion control for symmetrical fiber outside cgnat.
* **Privacy-First DNS:** DNSmasq chained to Stubby for upstream DNS-over-TLS (DoT) with built-in malware blocking.
* **Offline set for IOT and network devices:** nftables offline set to keep devices on lan only, no need for vlans.
* **Local NTP server:** chrony NTP server for offline set.
* **Hardware Longevity:** Zram memory compression and minimized systemd journal logging to protect SSD lifespans.
* **Secure VPN Gateway:** High-performance WireGuard server pre-configured with QR code profile generation for mobile devices.

---
## Quick info
* WAN = enp2s0
* LAN = enp3s0
* WIREGUARD = wg0
* Ignore **sudo -i** if you are already in root shell, just follow the rest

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
#### Use the correct congestion scheduler for your enviroment / setup alongside targeted buffer parameters:

```bash
sudo nano /etc/sysctl.d/99-tcp-congestion.conf
```
##### congestion scheduler for symmetric fiber with its own ipv4 address, no cgnat
```ini
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
```
---

##### congestion scheduler for Cable/Coax/DSL
```ini
net.core.default_qdisc = cake
net.ipv4.tcp_congestion_control = cubic
```

<details>
  <summary>optional tweak to set 92% bandwidth limitation for better bufferbloat for cake</summary>

###### Bandwidth tweak for cake

```bash
sudo -i
nano setup-cake.sh
```
```bash
#!/usr/bin/env bash
set -euo pipefail

# Ensure root
if [[ $EUID -ne 0 ]]; then
   echo "Please run as root (sudo ./setup-cake.sh)"
   exit 1
fi

echo "=== CAKE SQM Configuration Helper (92% Bottleneck Target) ==="
read -rp "Enter your WAN interface name (e.g., enp1s0, eth0): " WAN_IF
read -rp "Enter your advertised DOWNLOAD speed in Mbps (e.g., 500): " DOWN_MBPS
read -rp "Enter your advertised UPLOAD speed in Mbps (e.g., 50): " UP_MBPS

# Calculate 92% in kbit (Mbps * 1000 * 0.92 = Mbps * 920)
DOWN_KBIT=$(( DOWN_MBPS * 920 ))
UP_KBIT=$(( UP_MBPS * 920 ))

echo ""
echo "Calculated CAKE limits (92%):"
echo "  Download (ingress via ifb0): ${DOWN_KBIT}kbit"
echo "  Upload   (egress via ${WAN_IF}): ${UP_KBIT}kbit"
echo ""

# Create the persistent apply script
cat <<EOF > /usr/local/sbin/apply-cake.sh
#!/usr/bin/env bash
set -e

WAN="${WAN_IF}"
IFB="ifb0"
DOWN="${DOWN_KBIT}kbit"
UP="${UP_KBIT}kbit"

# Clean existing qdiscs
tc qdisc del dev "\$WAN" root 2>/dev/null || true
tc qdisc del dev "\$WAN" ingress 2>/dev/null || true
tc qdisc del dev "\$IFB" root 2>/dev/null || true

# Egress (Upload) shaping on WAN
tc qdisc add dev "\$WAN" root cake bandwidth "\$UP" diffserv4 nat wash

# Ingress (Download) shaping via IFB
modprobe ifb numifbs=1
ip link set dev "\$IFB" up
tc qdisc add dev "\$WAN" handle ffff: ingress
tc filter add dev "\$WAN" parent ffff: protocol all u32 match u32 0 0 action mirred egress redirect dev "\$IFB"
tc qdisc add dev "\$IFB" root cake bandwidth "\$DOWN" diffserv4 nat ingress wash
EOF

chmod +x /usr/local/sbin/apply-cake.sh

# Create systemd service so it survives reboots
cat <<EOF > /etc/systemd/system/cake-sqm.service
[Unit]
Description=CAKE SQM Traffic Shaping
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/apply-cake.sh

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now cake-sqm.service

echo "Done! CAKE is active and enabled on boot."
echo "To adjust speeds later, edit /usr/local/sbin/apply-cake.sh and run: systemctl restart cake-sqm"
```
```bash
chmod +x setup-cake.sh
./setup-cake.sh
```
###### 92% Bandwidth limitation should now be set and work
</details>

---

##### congestion scheduler for CGNAT / Shared Residential
```ini
net.core.default_qdisc = fq_codel
net.ipv4.tcp_congestion_control = cubic
```

#### Optimize internal queue depth allocations:
```bash
sudo nano /etc/sysctl.d/99-router-latency.conf
```
```ini
net.ipv4.tcp_low_latency = 1
net.core.netdev_max_backlog = 5000
```
#### Optional fiber optimization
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
#### Commit all core network routing states to runtime:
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
```bash
#!/usr/sbin/nft -f
# Clear any existing rules for a clean, atomic reload
flush ruleset

# Interface Definitions (Edit these to match your hardware)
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

    set ftp_whitelist {
        type ipv4_addr
        elements = { 123.123.123.123 }
    }
	
    chain input {
        type filter hook input priority filter; policy drop;

        # Drop only malformed, out-of-window, or unrecognized packets
        ct state invalid drop
        # Allow established and related traffic (Stateful inspection)
        ct state established,related accept
        # Allow Loopback (Localhost) - handles both IPv4 and IPv6 loopback
        iif "lo" accept

        # --- Uncomment below to enable IPv6 WAN requirements ---
        # iifname $WAN_IF icmpv6 type { nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert, packet-too-big, destination-unreachable, time-exceeded, parameter-problem } accept
        # iifname $WAN_IF udp dport 546 accept

        # Allow Ping & Router Services from LAN and VPN
        iifname $LAN1_IF icmp type echo-request accept
        iifname { $LAN1_IF, $VPN_IF } accept

        # WireGuard VPN Handshake
        iifname $WAN_IF udp dport 51820 accept
    }

    chain forward {
        type filter hook forward priority filter; policy drop;

        # Drop only malformed, out-of-window, or unrecognized packets
        ct state invalid drop

        # Offline Set Blocks (Evaluated before established connections to sever active states immediately on reload)
        iifname $LAN1_IF oifname $WAN_IF ip saddr @offline drop
        iifname $WAN_IF oifname $LAN1_IF ip daddr @offline drop

        # Allow established and related traffic (Stateful inspection)
        ct state established,related accept

        # TCPMSS Clamping for WireGuard
        tcp flags & (syn|rst) == syn tcp option maxseg size set rt mtu

        # Reject DoT so standard devices fall back to Port 53
        iifname $LAN1_IF ip saddr != @dns_bypass meta l4proto { tcp, udp } th dport 853 reject

        # Allow DNAT Port Forwards
        ct status dnat accept

        # Reject internal IPv6 traffic so devices fail over to IPv4 immediately (Comment out if enabling IPv6)
        iifname $LAN1_IF oifname $WAN_IF meta nfproto ipv6 reject with icmpv6 type admin-prohibited

        # Outbound WAN & Inter-LAN/VPN Forwarding
        iifname { $LAN1_IF, $VPN_IF } oifname $WAN_IF accept
        iifname $LAN1_IF oifname $VPN_IF accept
        iifname $VPN_IF oifname $LAN1_IF accept
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }

    chain prerouting {
        type nat hook prerouting priority dstnat; policy accept;

        # Allow @dns_bypass devices to use external DNS on port 53
        iifname $LAN1_IF ip saddr @dns_bypass meta l4proto { tcp, udp } th dport 53 accept

        # Redirect external Port 53 queries from all other LAN/VPN devices to local dnsmasq
        iifname { $LAN1_IF, $VPN_IF } fib daddr type != local meta l4proto { tcp, udp } th dport 53 redirect to :53

        # Redirect external NTP queries to local chrony
        iifname $LAN1_IF fib daddr type != local udp dport 123 redirect to :123

        # EXAMPLES
        # HOST1 (192.168.10.70)
        ## FTP
        #iifname $WAN_IF tcp dport { 990, 40000-40100 } dnat ip to 192.168.10.70
		# OR rule below for using the ftp_whitelist set, remember to change the dummy ip in that set
        #iifname $WAN_IF ip saddr @ftp_whitelist tcp dport { 990, 40000-40100 } dnat ip to 192.168.10.70
        ## MINECRAFT BEDROCK DEDICATED SERVER
        #iifname "$WAN_IF tcp dport 19134 dnat ip to 192.168.10.70
        #iifname $WAN_IF udp dport { 19134, 19145-19154 } dnat ip to 192.168.10.70

        # HOST2 (192.168.10.5)
        ## SUNSHINE
        #iifname $WAN_IF tcp dport { 47984, 47989, 48010 } dnat ip to 192.168.10.5
        #iifname $WAN_IF udp dport { 47998-48000, 48002, 48010 } dnat ip to 192.168.10.5
        ## XBOX APP PORTFORWARD
        #iifname $WAN_IF tcp dport 3074 dnat ip to 192.168.10.5
        #iifname $WAN_IF udp dport 3074 dnat ip to 192.168.10.5

        # XBOX SERIES S (192.168.10.93)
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

```bash
table inet filter {
	set offline {
		type ipv4_addr
		elements = { 192.168.10.199, 192.168.10.201,
			     192.168.10.202, 192.168.10.203,
			     192.168.10.204 }
	}

	set dns_bypass {
		type ipv4_addr
		elements = { 192.168.10.91, 192.168.10.92,
			     192.168.10.93 }
	}

	set ftp_whitelist {
		type ipv4_addr
		elements = { 123.123.123.123 }
	}

	chain input {
		type filter hook input priority filter; policy drop;
		ct state invalid drop
		ct state established,related accept
		iif "lo" accept
		ip6 nexthdr ipv6-icmp drop
		iif "enp3s0" icmp type echo-request accept
		iif "enp3s0" accept
		iifname "wg0" accept
		iif "enp2s0" udp dport 51820 accept
		iif "enp2s0" drop
	}

	chain forward {
		type filter hook forward priority filter; policy drop;
		ct state invalid drop
		iif "enp3s0" oif "enp2s0" ip saddr @offline drop
		iif "enp2s0" oif "enp3s0" ip daddr @offline drop
		ct state established,related accept
		tcp flags & (syn | rst) == syn tcp option maxseg size set rt mtu
		iif "enp3s0" ip saddr != @dns_bypass tcp dport 853 reject with icmp port-unreachable
		iif "enp3s0" ip saddr != @dns_bypass udp dport 853 reject with icmp port-unreachable
		ct status dnat accept
		iif "enp3s0" oif "enp2s0" reject with icmpv6 admin-prohibited
		iif "enp3s0" oif "enp2s0" accept
		iifname "wg0" oif "enp2s0" accept
		iif "enp3s0" oifname "wg0" accept
		iifname "wg0" oif "enp3s0" accept
		iif "enp2s0" drop
	}

	chain output {
		type filter hook output priority filter; policy accept;
	}

	chain prerouting {
		type nat hook prerouting priority dstnat; policy accept;
		iif "enp3s0" ip saddr @dns_bypass meta l4proto { tcp, udp } th dport 53 accept
		iif "enp3s0" udp dport 53 redirect to :53
		iif "enp3s0" tcp dport 53 redirect to :53
		iifname "wg0" udp dport 53 redirect to :53
		iifname "wg0" tcp dport 53 redirect to :53
		iif "enp3s0" udp dport 123 redirect to :123
	}

	chain postrouting {
		type nat hook postrouting priority srcnat; policy accept;
		meta nfproto ipv4 oif "enp2s0" masquerade
	}
}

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
#  - 0::1@5353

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
#server=::1#5353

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
Replace the dummy mac addresses with your own, but use : as in how the dummy macs are presented,
then the local ip address you want it to always have, and lastly hostname to make it easy to see and connect too.

Now we need to make sure same hostnames are in our local hosts file that handle local lan adressing
```bash
sudo nano /etc/hosts
```
Copy below or replicate with your own static set ip's and hostnames like in the examples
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
#### Should look something like this when clients have used it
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
sudo mkdir -p /etc/wireguard && sudo mkdir -p /etc/wireguard/keys && sudo mkdir -p /etc/wireguard/config &&sudo -i
cd /etc/wireguard/keys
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
cd /etc/wireguard/keys
umask 077
```
### 6.2 Get keys
Name of the key file will be listed above the key using command below, making it easy to see keys and key names.
```bash
sudo -i
cd /wireguard/keys
head -n 1 *.key
```
### 6.3 Server Interface Assignment (`wg0.conf`)
```bash
sudo -i
cd /etc/wireguard
umask 077
nano wg0.conf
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
### 6.4 Mobile Device Onboarding (QR Deploy)
Construct local peer file structures matching individual hardware profiles (e.g., phone.conf):
```bash
sudo -i
cd /wireguard/config
umask 077
nano phone.conf
```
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
Render config as QR code
```bash
qrencode -t ansiutf8 < phone.conf
```
```bash
exit
```
To remake QR code from config
```bash
sudo -i
cd /etc/wireguard/conf
qrencode -t ansiutf8 < phone.conf
```
```bash
exit
```
---

## 📄 License

This project is open-source and licensed under the **MIT License**. Feel free to use, modify, and distribute it as you see fit. See the accompanying `LICENSE` file for full legal details.

