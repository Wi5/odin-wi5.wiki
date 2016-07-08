UNDER CONSTRUCTION
## Before start...
There is a script that automatically builds an OpenWrt image which you can flash in your AP. You can find it here: https://github.com/Wi5/odin-wi5/tree/master/Odin_Wi5_firmware_build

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

      ~$ mkdir openwrt
      ~$ cd openwrt

Clone the repository from git (https://dev.openwrt.org/wiki/GetSource)

      ~/openwrt$ git clone git://git.openwrt.org/15.05/openwrt.git trunk

### Configure OpenWRT sources
We are going to add some extra packages to the OpenWRT sources:

1. Move **feeds.conf.default** to **feeds.conf**

        ~/openwrt/trunk$ mv feeds.conf.default feeds.conf

2. Update the menuconfig with the new sources (**make sure you are connected to the Internet!!**) with:

        ~/openwrt/trunk$ ./scripts/feeds update -a

3. Add all the packages to OpenWRT sources:

        ~/openwrt/trunk$ ./scripts/feeds install -a

Now we configure the architecture through the **menuconfig**: 

        ~/openwrt/trunk$ make menuconfig

* Select your architecture 

          'Target System': Atheros AR71xxx/Ar9xxx

* Select **squashfs** in `Target images`. This way, you will be able to flash the new firmware maintaining the configuration files

Then we create a default .config for the choosen architecture:

      ~/openwrt/trunk$ make defconfig

Check prerequisites:

      ~/openwrt/trunk$ make prereq

And now we configure sources through the **menuconfig**: 

        ~/openwrt/trunk$ make menuconfig
   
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
				
* Install support for **tun/tap interface**

          Kernel modules / Network Support  / kmod-tun

* Again in Network, install **tcpdump**:

          Network / tcpdump

* Again in Network, install **openvswitch modules** and requirements:

          Network   /	openvswitchswitch
		    /	openvswitch-ipsec

          Kernel modules / Cryptographic API modules / kmod-crypto-crc32c

          Kernel modules / Libraries  /	kmod-lib-crc32c

* Add the **Support for wireless debugging** in ath9k driver (this will call **debug.c**).

          Kernel modules / Wireless drivers / kmod-ath / Atheros wireless debugging

  **Note:** This will set the flag `CONFIG_PACKAGE_ATH_DEBUG=y` in the `.conf` file.

* In order to avoid that the image you are trying to build is too big for the device, we will remove some packages (note that we have selected these, but others could also be removed):

          Network / odhcpd
          Network / odhcp6c

* Remove the **"CONFIG_USE_MIPS16=y"** option. Uncheck the MIPS16 option:

          Advanced config. options/ Target opt./ Build packages with MIPS16 instructions

**Optional:** Add other drivers for e.g. USB 802.11 devices. In our case, we are using an extra wireless interface (TP-Link TL-WN722N), which has an ath9k chip. So you have to mark the driver:

          Kernel modules / Wireless drivers / kmod-aht9k-htc

* **Save and exit** from menuconfig. The changes will be written to .config.

### Build

