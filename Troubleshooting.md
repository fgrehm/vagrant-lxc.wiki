In order to find out more about what's going on under the hood on vagrant, prepend `VAGRANT_LOG=debug` to your `vagrant` commands. For `lxc-start`s debugging set `LXC_START_LOG_FILE` and for `redir` debugging use `REDIR_LOG`:

```
REDIR_LOG=1 LXC_START_LOG_FILE=/tmp/lxc-start.log VAGRANT_LOG=debug vagrant up
```

This will output A LOT of Vagrant debugging information on your terminal, `lxc-start` stuff to `/tmp/lxc-start.log` and `redir` related output to `/var/log/syslog`.

Another way of investigating what's going on under the hood and tracking down if the problem is on vagrant-lxc or with your setup is to start the container on the foreground with plain old `lxc-start`. So given that you have a vm called `db` on your `Vagrantfile`, you can run the command below and have a look at the output:

```
lxc-start -n $(cat .vagrant/machines/db/lxc/id)
```

## I'm unable to restart containers!

It can be many things including a bug on specific linux kernel (3.5.0-17.28), so make sure you are using a version different than that one. More information can be found on:

* https://bugzilla.kernel.org/show_bug.cgi?id=47181
* https://bugs.launchpad.net/ubuntu/+source/linux/+bug/1021471
* https://bugs.launchpad.net/ubuntu/+source/linux/+bug/1065434

The problem might also be related to the additional customizations you are specifying on your `Vagrantfile`, please try creating a container using no custom configs before submitting a bug report.

## I'm hitting errors related to running commands with `sudo` / test-kitchen

Try commenting out the `Defaults requiretty` line from your `/etc/sudoers` file if it exists as it [has been reported as the cause of pain](https://github.com/fgrehm/vagrant-lxc/issues/281#issuecomment-43416409).

## I'm seeing a "The `lxc` package does not seem to be installed or is not accessible on the PATH." error

Make sure you have the package around and try removing the 'Defaults requiretty' from your sudoers file as as described above.

## I'm [having trouble](https://github.com/fgrehm/vagrant-lxc/issues/158) with [Berkshelf](https://github.com/RiotGames/berkshelf) / [librarian-chef](https://github.com/applicationsonline/librarian-chef)!

Unfortunately it is an issue with [Berkshelf](https://github.com/RiotGames/berkshelf/pull/525) and [librarian](https://github.com/applicationsonline/librarian/issues/151) which causes provisioning to fail.

## Can't install software on containers!

This seems to be related to some `iptables` rules declared on hosts, see [#94](https://github.com/fgrehm/vagrant-lxc/issues/94#issuecomment-19504659) for more information

## Can't use `ufw` on guest containers

There seems to be an issue with Kernel module loading on vagrant-lxc boxes. See [#104](https://github.com/fgrehm/vagrant-lxc/issues/104) and [this message](http://sourceforge.net/mailarchive/forum.php?thread_name=CAAeCd-Mchd9Ee_zEbUDC4W1MS%2B8kQxSeQ0ybGaidL2rP8w7A5Q%40mail.gmail.com&forum_name=lxc-users) on lxc-users mailing list for more information

## I'm using Eclipse to launch vagrant-lxc containers and I'm getting errors executing lxc commands.

See [#88](https://github.com/fgrehm/vagrant-lxc/issues/88) for more information

## `apt-get update` hangs at 0%

When running `apt-get update` it sits at 0% downloading forever.  This appears to be a problem with MTU sizes.  Try setting this in your Vagrantfile with decreasing MTU sizes until it works:

```ruby
  config.vm.provider :lxc do |lxc|
    lxc.customize 'network.mtu','1400'
  end
```