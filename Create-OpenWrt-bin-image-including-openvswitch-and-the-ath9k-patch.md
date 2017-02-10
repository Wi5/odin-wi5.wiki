UNDER CONSTRUCTION
## Before start...
There is a script that automatically builds an OpenWrt image which you can flash in your AP. You can find it here: https://github.com/Wi5/odin-wi5/tree/master/Odin_Wi5_firmware_build

If that script does not work in your computer, you can follow the next steps.

Note: They are valid for OpenWrt 15.05.1: https://downloads.openwrt.org/chaos_calmer/15.05.1/

### Linux version


### Install required packages [building environment]
If you don’t have them, install these tools as root:** ncurses, svn, awk, build-essential, git**

In Debian, you can use:

      apt-get update
      apt-get install ncurses svn awk build-essential git

In Ubuntu, you can install

      apt-get install subversion libssl-dev zlibc zlib1g zlib1g-dev gzip gawk libncurses5-dev git build-essential

***

## Building an OpenWRT image
### Clone OpenWRT sources
Create the folder were the source will be downloaded (e.g. openwrt )

      ~$ mkdir openwrt
      ~$ cd openwrt

Clone the repository from git (https://dev.openwrt.org/wiki/GetSource)

      ~/openwrt$ git clone git://git.openwrt.org/15.05/openwrt.git trunk

### Configure OpenWrt sources
We are going to add some extra packages to the OpenWrt sources:

1. Move **feeds.conf.default** to **feeds.conf**

        ~/openwrt/trunk$ mv feeds.conf.default feeds.conf

Prepare menuconfig, to add some optional packages (including openvswitch). The configurations of menuconfig are stored in the `.config` file.

Note: If you want to reset your menuconfig, just delete the .config file.


2. Update the menuconfig with the new sources (**make sure you are connected to the Internet!!**) with:

        ~/openwrt/trunk$ ./scripts/feeds update -a

3. Add all the packages to OpenWrt sources:

        ~/openwrt/trunk$ ./scripts/feeds install -a

Note: With `–a` you install all possible packages. Another option is to install per-package (`-p`). You can then e.g. install individual packages. For example, if you only want to add Luci to the menuconfig:

        ~/openwrt/trunk$ ./scripts/feeds install -a -p luci


### Select the architecture through the **menuconfig**: 

        ~/openwrt/trunk$ make menuconfig

* Select your architecture:

          'Target System': Atheros AR71xxx/Ar9xxx

* Select your device. Some examples:

- select 	'Target Profile': TP-LINK TL-WR1043ND
	or 	'Target Profile': TP-LINK Archer C5/C7

* Select **squashfs** in `Target images`. This way, you will be able to flash the new firmware maintaining the configuration files.

* Save and exit menuconfig.


### create a default .config for the choosen architecture:

      ~/openwrt/trunk$ make defconfig

Check prerequisites:

      ~/openwrt/trunk$ make prereq

Now, you have a complete environment for cross-compilation in OpenWrt.

### Select the packages through the **menuconfig**

Run again the **menuconfig** to configure the sources:

        ~/openwrt/trunk$ make menuconfig
   
Note: If you use `<*>` it compiles the package and adds it to the .bin firmware. You should use this option.

If you use `<M>` it compiles the package but it does not add it to the .bin firmware.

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

* Install the dummy network interface

          Kernel modules / Network Devices / kmod-dummy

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

* **Optional** In order to avoid that the image you are trying to build is too big for the device, we will remove some packages (note that we have selected these, but others could also be removed):

          Network / odhcpd
          Network / odhcp6c

* Remove the **"CONFIG_USE_MIPS16=y"** option. Uncheck the MIPS16 option:

          Advanced config. options/ Target opt./ Build packages with MIPS16 instructions

* **Optional:** Add other drivers for e.g. USB 802.11 devices. In our case, we are using an extra wireless interface (TP-Link TL-WN722N), which has an ath9k chip. So you have to mark the driver:

          Kernel modules / Wireless drivers / kmod-aht9k-htc

* **Save and exit** from menuconfig. The changes will be written to .config.

### Do the final build

Check the prerequisites

          ~/openwrt_2016/trunk$ make prereq

In order to cross-compile a complete OpenWrt, run:

           ~/openwrt_2016/trunk$ make

(This may take several minutes)

Note: If you want to see in detail what is going on, run $ make V=s


## Patch the wireless driver


## Flash the `.bin` file in your device
