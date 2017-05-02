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


## Terminology

- **Odin Controller**: The entity (a PC) who controls the whole system. It
is an application which runs on top of Floodlight Openflow controller.
- **Odin Agent** / **Access Point** / **AP**: It runs Click Modular Router with Odin elements,
and communicates with the Odin Controller in two ways: through a control socket,
and through Openflow protocol.
- **STA** / **Client**: The terminals that connect to the APs.
- **LVAP**: A light virtual Access Point, which is in charge of each STA
connected to an Odin AP. It is a 4-tuple including a) the STA MAC address
(the real MAC); b) its static IP address (the IP of the wireless interface
of the STA); c) a BSSID that the AP will use for communicating with this
single STA; and d) the SSID that the AP will use for communicating with this
single STA.

This is a scheme of these elements, for the particular case of the router TP-Link AC1750 (note that the names of the network interfaces may change for other routers):

![Scheme of the different entities](https://github.com/Wi5/odin-wi5/blob/master/pictures/scheme_odin_controller%26AP_with_mon1_v4.png)

As you may observe, we have used different interfaces for the Data plane and the Control plane, in order to separate them.


## References

The system is described in the following Masters' thesis:
http://lalithsuresh.files.wordpress.com/2011/04/lalith-thesis.pdf

You may find some information in this article:
https://www.usenix.org/system/files/conference/atc14/atc14-paper-schulz_zander.pdf

And this is a presentation:
https://www.usenix.org/conference/atc14/technical-sessions/presentation/schulz-zandery

You can find some information and results in this research paper. Please refer to it if you are using this software: Luis Sequeira, Juan Luis de la Cruz, Jose Ruiz-Mas, Jose Saldana, Julian Fernandez-Navajas, Jose Luis Almodovar, "[Building an SDN Enterprise WLAN Based on Virtual APs](http://diec.unizar.es/~jsaldana/personal/letter_handoff_2016.pdf)," IEEE Communications Letters, vol. 21, no. 2, pp. 374-377, Feb. 2017. doi [10.1109/LCOMM.2016.2623602](http://dx.doi.org/10.1109/LCOMM.2016.2623602).