The Ubuntu 12.04/13.04 stock kernels Linode provides lack full `LXC` support, so you need to upgrade to a new kernel and change the bootloader to run `LXC` containers using `vagrant-lxc`.

## Getting Started

As usual, you should start with refreshing your package listings:

        sudo apt-get update && sudo apt-get upgrade

## Basic Requirements

Next up, you need `redir` (needed for `vagrant-lxc`), the `lxc` userland tools, and a virtualization-aware kernel (since Linode is a Xen environment and we need full `LXC` support). Ubuntu provides the `linux-virtual` package for that:

        sudo apt-get install redir lxc linux-virtual

## Configuring GRUB

To boot this new kernel, you need `pv-grub`, a tweaked GRUB that Linode knows how to use:

        sudo apt-get install grub-legacy-ec2

This will prompt you for a target device - choose `xvda`. You then need to patch `/boot/grub/menu.lst` by hand. Uncomment the following line and add `rootflags=nobarrier` to it:

        - # defoptions=console=hvc0
        + defoptions=console=hvc0 rootflags=nobarrier

And then re-generate the GRUB config by doing:

         sudo update-grub-legacy-ec2

## Rebooting

Before rebooting, go into your Linode dashboard, click on the `Edit` link in your active configuration profile, go to the `Kernel` drop-down and select `pv-grub-x86_XX` (where XX is 64 for a 64-bit OS, etc.)

You can then reboot - `sudo lxc-checkconfig` should report all `LXC` features as enabled.

### Credits

This wiki page is a summarized version of [this post](http://kung-fu-tzu.ru/posts/2012/12/09/linode-lxc/), which has more background information on using `LXC` directly.