**DISCLAIMER**: ONLY TESTED ON FEDORA 20

_There is a known issue with SSH for some base boxes, please keep an eye on [GH-171](https://github.com/fgrehm/vagrant-lxc/issues/171) for the latest information_

## Versions:
 
* Fedora 20 x86_64
* Vagrant 1.3.4
* Vagrant-LXC 0.6.3

## Install lxc and redir:

    $ sudo yum install lxc redir

## Configure systemd for lxc networking

* */etc/systemd/system/lxc-net.service*
```
[Unit]
Description=Bridge interface for LXC Containers

[Service]
Type=oneshot

# Bring up bridge interface
ExecStart=/sbin/brctl addbr lxcbr0
ExecStart=/sbin/ip address add 192.168.150.1/24 dev lxcbr0
ExecStart=/sbin/ip link set lxcbr0 up

RemainAfterExit=yes

# Bring bridge interface down
ExecStop=/sbin/ip link set lxcbr0 down
ExecStop=/sbin/brctl delbr lxcbr0
```

* */etc/systemd/system/lxc-dhcp.service*
```
[Unit]
Requires=lxc-network.service
Requires=sys-devices-virtual-net-lxcbr0.device
After=sys-devices-virtual-net-lxcbr0.device

[Service]
ExecStart=/sbin/dnsmasq \
            --dhcp-leasefile=/var/run/lxc-dnsmasq.leases \
            --user=qemu \
            --group=qemu \
            --keep-in-foreground \
            --listen-address=192.168.150.1 \
            --except-interface=lo \
            --bind-interfaces \
            --dhcp-range=192.168.150.2,192.168.150.254

[Install]
WantedBy=default.target
```
* Enable lxc-dhcp.service
```    
$ sudo systemctl enable lxc-dhcp.service
```

Credits for systemd configuration go to [@riccieri](https://github.com/fgrehm/vagrant-lxc/issues/109#issuecomment-21274392)

## Configure firewalld

1. Open *firewall* application.
2. Switch to *permanent* configuration mode.
3. On public zone:
  * Enable masquerading.
4. On trusted zone:
  * Add *lxcbr0* to interfaces tab.
  * On top tab *Direct Configuration* add the following rule:
     * ipv: ipv4
     * table: mangle
     * Chain: POSTROUTING
     * Priority: 0 (Change it to fit your needs)
     * Args: -p udp --dport bootpc -j CHECKSUM --checksum-fill

**NOTE**: The last step of adding a rule is only needed if running Debian (or other distros) with ancient DHCP clients.

## Final step

* Reboot :-)