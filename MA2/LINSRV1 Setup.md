You can absolutely turn a Debian box into a “fake ISP” that hands out IPs, resolves DNS, and hosts test repos/websites. Think of it as four services layered together: **DHCP + DNS + Web (for sites) + Repo mirror**.

I’ll give you a clean, practical setup that matches your topology.

---

# 1) Network Setup (ISP side)

Your Debian “ISP” machine should sit on the same network as pfSense WAN (vmx1).

Example:

- Debian ISP IP: `192.168.1.1/24`
    
- pfSense WAN: DHCP (will get something like `192.168.1.100`)
    

Configure Debian interface:

```bash
sudo nano /etc/network/interfaces
```

```ini
auto eth0
iface eth0 inet static
  address 192.168.1.1
  netmask 255.255.255.0
```

Restart:

```bash
sudo systemctl restart networking
```

---

# 2) DHCP Server (gives pfSense its WAN IP)

Install:

```bash
sudo apt update
sudo apt install isc-dhcp-server
```

Edit config:

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

Example:

```conf
default-lease-time 600;
max-lease-time 7200;

subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.100 192.168.1.200;
  option routers 192.168.1.1;
  option domain-name-servers 192.168.1.1;
  option domain-name "lab.local";
}
```

Bind to interface:

```bash
sudo nano /etc/default/isc-dhcp-server
```

```bash
INTERFACESv4="eth0"
```

Start:

```bash
sudo systemctl enable isc-dhcp-server
sudo systemctl restart isc-dhcp-server
```

---

# 3) DNS Server (simulate the internet)

Use **BIND**.

Install:

```bash
sudo apt install bind9
```

### Configure local “internet” domain

Edit:

```bash
sudo nano /etc/bind/named.conf.local
```

Add:

```conf
zone "lab.local" {
  type master;
  file "/etc/bind/db.lab.local";
};
```

Create zone file:

```bash
sudo nano /etc/bind/db.lab.local
```

Example:

```dns
$TTL 604800
@   IN  SOA ns.lab.local. admin.lab.local. (
        2
        604800
        86400
        2419200
        604800 )

@       IN  NS      ns.lab.local.
ns      IN  A       192.168.1.1

repo    IN  A       192.168.1.1
www     IN  A       192.168.1.1
test    IN  A       192.168.1.1
```

Restart:

```bash
sudo systemctl restart bind9
```

---

# 4) Web Server (for websites + repo hosting)

Use **Apache HTTP Server**.

Install:

```bash
sudo apt install apache2
```

---

## Create test websites

Example:

```bash
sudo mkdir -p /var/www/test
echo "Hello from ISP test site" | sudo tee /var/www/test/index.html
```

Create virtual host:

```bash
sudo nano /etc/apache2/sites-available/test.conf
```

```apache
<VirtualHost *:80>
    ServerName test.lab.local
    DocumentRoot /var/www/test
</VirtualHost>
```

Enable:

```bash
sudo a2ensite test.conf
sudo systemctl reload apache2
```

---

# 5) Local APT Repository (for updates testing)

Install:

```bash
sudo apt install apt-mirror
```

Edit config:

```bash
sudo nano /etc/apt/mirror.list
```

Minimal example:

```conf
set base_path /var/spool/apt-mirror
set nthreads 5
set _tilde 0

deb http://deb.debian.org/debian bookworm main
clean http://deb.debian.org/debian
```

Run mirror:

```bash
sudo apt-mirror
```

---

## Serve repo via Apache

```bash
sudo ln -s /var/spool/apt-mirror/mirror/deb.debian.org/debian /var/www/html/repo
```

Now your repo is:

```
http://repo.lab.local/repo
```

---

# 6) Make pfSense Use This “ISP”

On pfSense WAN:

- DHCP → gets IP from Debian
    
- DNS → automatically set to `192.168.1.1`
    

---

# 7) Test from Inside Your Network

From a LAN client:

```bash
ping test.lab.local
curl http://test.lab.local
```

APT test:

```bash
sudo nano /etc/apt/sources.list
```

```bash
deb http://repo.lab.local/repo bookworm main
```

---

# 8) Optional (More Realistic ISP Behavior)

If you want to level this up:

### Add NAT (simulate real internet routing)

```bash
sudo apt install iptables
sudo sysctl -w net.ipv4.ip_forward=1
```

### Add caching DNS

Use:

```bash
sudo apt install unbound
```

### Add HTTPS sites

Use:

- self-signed certs
    
- or local CA from your lab
    

---

# Final Mental Model

Your Debian ISP is now:

- DHCP → gives pfSense WAN IP
    
- DNS → resolves fake “internet” domains
    
- Apache → hosts websites + repo
    
- apt-mirror → simulates Debian internet updates
    

---

If you want, I can help you:

- simulate multiple public IPs
    
- add reverse proxy behavior
    
- emulate real-world ISP filtering or outages
    
- or integrate your AD DNS with this setup cleanly