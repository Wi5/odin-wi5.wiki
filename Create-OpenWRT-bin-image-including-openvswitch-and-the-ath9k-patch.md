UNDER CONSTRUCTION
## Before start...
### Linux version
XXXX
### Install required packages [building environment]
If you don’t have them, install these tools as root:** ncurses, svn, awk, build-essential, git**

      apt-get update
      apt-get install ncurses svn awk build-essential git

***

## Building an OpenWRT image
### Clone OpenWRT sources
Create the folder were the source will be downloaded (e.g. openwrt )

      proyecto@minipc3:~ $ mkdir openwrt
      proyecto@minipc3:~ $ cd openwrt

Clone the repository from git (https://dev.openwrt.org/wiki/GetSource)

      proyecto@minipc3:~/openwrt$ git clone git://git.openwrt.org/14.07/openwrt.git trunk

### Configure OpenWRT sources
Create an empty menuconfig:

      proyecto@minipc3:~/openwrt/trunk$ make defconfig

Check the prerequisites:

      proyecto@minipc3:~/openwrt/trunk$ make prereq

Now, we are going to add some extra packages to the OpenWRT sources:

1. Move **feeds.conf.default** to **feeds.conf**

        proyecto@minipc3:~/openwrt/trunk$ mv feeds.conf.default feeds.conf

2. Add **Openvswitch feed** (required by Odin). With the next command, you introduce the repository of openvswitch into the feeds.conf file:

        proyecto@minipc3:~/openwrt/trunk$ echo 'src-git openvswitch git://github.com/ttsubo/openvswitch.git' >> feeds.conf

3. Update the menuconfig with the new sources (**make sure you are connected to the Internet!!**) with:

        proyecto@minipc3:~/openwrt/trunk$ ./scripts/feeds update -a

4. Add all the packages to OpenWRT sources:

        proyecto@minipc3:~/openwrt/trunk$ ./scripts/feeds install -a

Now we configure the sources through the **menuconfig**: 

     proyecto@minipc3:~/openwrt/trunk$ make menuconfig

* Select your architecture 

          'Target System': Atheros AR71xxx/Ar9xxx

* Select your device. Some examples:

           select 	'Target Profile': TP-LINK TL-WR1043ND
                     or 'Target Profile': TP-LINK Archer C5/C7

* Select **squashfs** in `Target images`. This way, you will be able to flash the new firmware maintaining the configuration files.

* Select **Luci**

           Luci / Collections / Luci

* Select nano and joe **editors** you like the most:

           Utilities / editors / nano
           Utilities / editors / joe

* In order to **support c++** calls, select:

           Base system / libstdcpp		GNU Standard C++ Library v3

* In order to **support USB drives**, select:

          kernel modules / USB support / kmod-usb-storage

          Kernel modules / filesystems / kmod-fs-ext4

                                       / kmod-fs-msdos

                                       / kmod-fs-vfat

          Native language support 	/ kmod-nls-cp437
                                        / kmod-nls-iso8859-13

				
* Install **openvpn-nossl** (required for creating tun/tap interfaces)

          Kernel modules / Network Support  / kmod-tun

          Network / VPN  / openvpn-nossl

* Again in Network, install **tcpdump**:

          Network / tcpdump

* Again in Network, install **openvswitch modules** and requirements:

          Network   /	openvswitchswitch-common
		    /	openvswitch-ipsec
		    /	openvswitch-switch

          Kernel modules / Cryptographic API modules / kmod-crypto-crc32c

          Kernel modules / Libraries  /	kmod-lib-crc32c

* **Save and exit** from menuconfig. The changes will be written to .config.

### Apply patches
* Apply **libatomic patch** (required by openvswitch, missing missing dependencies with libatomic)

  **Download** the file with the patch:

       proyecto@minipc3:~/openwrt/trunk$ git clone https://gist.github.com/7372af6d5d3bd1db5a88.git libatomic-patch

  **Apply** it:

       proyecto@minipc3:~/openwrt/trunk$ patch -b package/libs/toolchain/Makefile < libatomic-patch/openwrt-add-libatomic.patch

* Apply the patch to the ath9k driver


### Build