[UNDER CONSTRUCTION]

In this section we will develop one by one the steps to must take in order to have a running Odin environment. The steps are:

1. [Create OpenWrt image including openvswitch and ath9k patch](https://github.com/Wi5/odin/wiki/Create-OpenWRT-bin-image-including-openvswitch-and-the-ath9k-patch). So far, ath9k is the only chipset supported. If you have any of the supported routers, you can skip this step because you have the files to flash [here](https://github.com/Wi5/odin-wi5/tree/master/files%20to%20flash%20in%20the%20routers)
2. [Configure the network of the AP after flashing. Prepare OpenVswitch](https://github.com/Wi5/odin-wi5/wiki/Configure-the-network-of-the-AP-after-flashing.-Prepare-OpenVswitch)
3. [Cross compiling Click Modular Router for Odin](https://github.com/Wi5/odin-wi5/wiki/Cross-compiling-Click-Modular-Router-for-Odin)
4. [Install and test Odin controller](https://github.com/Wi5/odin-wi5/wiki/Install-and-test-Odin-controller)
5. [Run the whole Odin scenario](https://github.com/Wi5/odin-wi5/wiki/Run-the-whole-Odin-scenario). Before running, have a look to the [Sanity check](https://github.com/Wi5/odin-wi5/wiki/Sanity-check) list.

Note: In the future, we will provide scripts to create the OpenWrt `.bin`, with all the components, and also to install the Odin controller in an automatic way.

## About Odin

Odin is an SDN framework programmable enterprise WLANs. It provides a platform for developing typical enterprise WLAN services such as mobility management, load balancing, seamless handover, etc. as "network applications".

It was initially developed by Lalith Shuresh (https://github.com/lalithsuresh).

This is a fork with some improvements, being added within the H2020 Wi-5 (What to do With the Wi-Fi Wild West) Project (see http://www.wi5.eu/)


## Requirements for the agent/AP

- An OpenWrt wireless router (https://openwrt.org/)

- An ath9k driver-based Wi-Fi card. You should first patch the driver with the
patch provided in https://github.com/Wi5/odin-wi5/tree/master/odin-patch-driver-ath9k

- It must also be able to run Click Modular Router (https://github.com/kohler/click) with the Odin elements added (https://github.com/Wi5/odin-agent), and Open vSwitch.