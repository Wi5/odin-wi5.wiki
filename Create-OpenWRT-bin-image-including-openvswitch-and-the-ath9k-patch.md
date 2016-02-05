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