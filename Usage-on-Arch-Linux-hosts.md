# Method 1: libvirt

**This method works with both netctl and systemd-networkd.**

```
pacman -Sy --noconfirm ebtables libvirt
systemctl start libvirtd
systemctl enable libvirtd

cat <<-STR > /etc/lxc/default.conf
lxc.network.type = veth
lxc.network.link = virbr0
lxc.network.flags = up
STR
```

# Method 2: netctl

**For whatever reason it breaks after a machine restart on a VBox VM and the container is unable to reach the internet, but we are able to bring it up and ssh into it**

Based on information available at https://wiki.archlinux.org/index.php/User:Ams 

**The following will only work in you're using netctl. Before you begin, make sure you're using netctl and not systemd-networkd.**

```sh
sudo pacman -Sy --noconfirm lxc dnsmasq bridge-utils vagrant

cat <<-STR > /etc/lxc/default.conf
lxc.network.type = veth
lxc.network.link = lxcbr0
lxc.network.flags = up
lxc.network.hwaddr = 00:16:3e:xx:xx:xx
lxc.autodev = true
STR

cat <<-STR > /etc/netctl/lxcbr0
Description="Bridge connection"
Interface=lxcbr0
Connection=bridge
BindsToInterfaces=()
IP=static
Address=('10.0.3.1/24')
STR

cat <<-STR > /etc/dnsmasq-lxcbr0.conf
interface=lxcbr0
except-interface=lo
bind-interfaces

domain=lxc
dhcp-range=10.0.3.2,10.0.3.100,12h

host-record=lxchost.lxc,10.0.3.1
local=/lxc/
STR

cat <<-STR > /etc/systemd/system/dnsmasq-lxcbr0.service
[Unit]
Description=DHCP server for LXC containers.
Requires=netctl@lxcbr0.service
After=netctl@lxcbr0.service

[Service]
Type=forking
ExecStart=/usr/bin/dnsmasq -C /etc/dnsmasq-lxcbr0.conf --pid-file=/var/run/dnsmasq-lxcbr0.pid -u dnsmasq
PIDFile=/var/run/dnsmasq-lxcbr0.pid

[Install]
WantedBy=multi-user.target
STR

netctl switch-to lxcbr0

dnsmasq -C /etc/dnsmasq-lxcbr0.conf

iptables -t nat -A POSTROUTING -j MASQUERADE
# The iptables command allows NAT from anywhere to anywhere, so something more restrictive might be appropriate?

netctl enable lxcbr0
systemctl enable dnsmasq-lxcbr0
iptables-save > /etc/iptables/iptables.rules
systemctl enable iptables
echo "net.ipv4.ip_forward=1"> /etc/sysctl.d/ip_forward.conf
sysctl net.ipv4.ip_forward=1

```