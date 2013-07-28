## V3 boxes (for vagrant-lxc 0.4.0+)

| LINK | DESCRIPTION |
| ---  | ---         |
| [lxc-raring-amd64-2013-07-12.box](http://dl.dropbox.com/u/13510779/lxc-raring-amd64-2013-07-12.box) | Ubuntu 13.04 Raring x86_64 (Puppet 3.2.2) |
| [lxc-quantal-amd64-2013-07-12.box](http://dl.dropbox.com/u/13510779/lxc-quantal-amd64-2013-07-12.box) | Ubuntu 12.10 Quantal x86_64 (Puppet 3.2.2) |
| [lxc-precise-amd64-2013-07-12.box](http://dl.dropbox.com/u/13510779/lxc-precise-amd64-2013-07-12.box) | Ubuntu 12.04 Precise x86_64 (Puppet 3.2.2) |

* *If you need Chef support on V3 boxes please use [vagrant-omnibus](https://github.com/schisamo/vagrant-omnibus)*
* *If you need other boxes, you can use a V2 box or [build from sources](Base-boxes#building-your-own)*

## V2 boxes

| LINK | DESCRIPTION |
| ---  | ---         |
| [lxc-raring-amd64-2013-05-08.box](http://dl.dropbox.com/u/13510779/lxc-raring-amd64-2013-05-08.box) | Ubuntu 13.04 Raring x86_64 (Puppet 3.1.1) |
| [lxc-quantal-amd64-2013-05-08.box](http://dl.dropbox.com/u/13510779/lxc-quantal-amd64-2013-05-08.box) | Ubuntu 12.10 Quantal x86_64 (Puppet 3.1.1 & Chef 11.4.0) |
| [lxc-precise-amd64-2013-05-08.box](http://dl.dropbox.com/u/13510779/lxc-precise-amd64-2013-05-08.box) | Ubuntu 12.04 Precise x86_64 (Puppet 3.1.1 & Chef 11.4.0) |
| [lxc-sid-amd64-2013-05-08.box](http://dl.dropbox.com/u/13510779/lxc-sid-amd64-2013-05-08.box) | Debian Sid (Puppet 3.1.1) |
| [lxc-wheezy-amd64-2013-05-08.box](http://dl.dropbox.com/u/13510779/lxc-wheezy-amd64-2013-05-08.box) | Debian Wheezy (Puppet 3.1.1) |
| [lxc-squeeze-amd64-2013-05-08.box](http://dl.dropbox.com/u/13510779/lxc-squeeze-amd64-2013-05-08.box) | Debian Squeeze (Puppet 3.1.1) |

*Please note that I'm currently using only the quantal x86_64 on a daily basis,
and I've only done some basic testing with the others*

## Building your own

Although the official documentation says it is only supported for VirtualBox environments, you can use the [`vagrant package`](http://docs.vagrantup.com/v2/cli/package.html) to export a `.box` file from an existing vagrant-lxc container.

There is also a set of [rake tasks](https://github.com/fgrehm/vagrant-lxc/tree/master/tasks) that you can use to build base boxes as needed. By default it won't include any provisioning tool and you can pick the ones you want by providing some environment variables.

You can find out more information about building base boxes on this [blog post](http://fabiorehm.com/blog/2013/07/18/crafting-your-own-vagrant-lxc-base-box/).

For example:

```
PUPPET=1 rake boxes:v3:ubuntu:build:precise64
```

Will build a Ubuntu Precise x86_64 box with Puppet pre-installed.

## Community contributed boxes / scripts

| LINK | DESCRIPTION |
| ---  | ---         |
| [lxc-squeeze64-puppet3-2013-07-27.box](https://dl.dropboxusercontent.com/u/67225617/lxc-vagrant/lxc-squeeze64-puppet3-2013-07-27.box) | Debian 6 Squeeze x86_64 (Puppet 3.2.3) |
| [lxc-wheezy64-puppet3-2013-07-27.box](https://dl.dropboxusercontent.com/u/67225617/lxc-vagrant/lxc-wheezy64-puppet3-2013-07-27.box) | Debian 7 Squeeze x86_64 (Puppet 3.2.3) |

*TODO: Add yours here :)*