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





### Build