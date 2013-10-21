# ONLY TESTED ON FEDORA 20

* Versions:
 
1. Fedora 20 x86_64
2. Vagrant 1.3.4
3. Vagrant-LXC 0.6.3

* Install lxc and redir:

    `$ sudo yum install lxc redir`

* Configure systemd for lxc networking
 
 Use service files from: [Arch related issue](https://github.com/fgrehm/vagrant-lxc/issues/109)
 
 I had to modify the user under which dnsmasq runs on *lxc-dhcp.service*.

   `$ sudo systemctl enable lxc-dhcp.service`

* Configure firewalld

 If running as desktop, open firewall UI, switch to *permanent* configuration and add *lxcbr0* to *trusted* zone on *Interfaces* tab.

* Final step

 Reboot or re/start services manually, *end*.
