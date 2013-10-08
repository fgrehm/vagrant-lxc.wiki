## How can I store container's rootfs on a separate partition?

Before the 0.3.0 version of this plugin, there used to be a support for specifying the container's rootfs path from the Vagrantfile, on 0.3.0 this was removed as you can achieve the same effect by symlinking or mounting `/var/lib/lxc` on a separate partition.


## Does NFS synced folders work?

I don't have any plans to support it and will behave as a "normal" synced folder so we can share the same settings with VBox machines.


## How can I set a static IP for the container?

At some point [Vagrant's network configurations will be supported](https://github.com/fgrehm/vagrant-lxc/issues/120), for now you can [use the provider block](https://github.com/fgrehm/vagrant-lxc#advanced-configuration) like:

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "quantal64"
  config.vm.provider :lxc do |lxc|
    lxc.customize 'network.ipv4', '10.0.3.15/24'
  end
end
```

Please keep in mind that it won't work for *any* IP you pass in, please check [this issue](https://github.com/fgrehm/vagrant-lxc/issues/85) for more information.


## How can I build a base box / container?

See the [[Base boxes]] page of this wiki.


## I'm having trouble with [Berkshelf](https://github.com/RiotGames/berkshelf) / [librarian-chef](https://github.com/applicationsonline/librarian-chef)!

Unfortunately it is an issue with [Berkshelf](https://github.com/RiotGames/berkshelf/pull/525) and [librarian](https://github.com/applicationsonline/librarian/issues/151) which causes provisioning to fail.