In this page we summarize our experiences while adapting Odin (Initially created by [Lalith Suresh](https://github.com/lalithsuresh)) to its use in the H2020 Wi-5 project ([Wi5](http://www.wi5.eu)).

If you want to build it, follow the [Steps for setting up your own Odin Enviroment](https://github.com/Wi5/odin-wi5/wiki/Steps-for-setting-up-your-own-Odin-Enviroment)

Our aim is to share experiences and to gather interested people.

The H2020 Wi-5 Project (What to do With the Wi-Fi Wild West) proposes an architecture based on an integrated and coordinated set of smart solutions. The overall approach of the project can be summarised as follows:

* Define the use cases, the requirements, and system architecture for a mature Wi-Fi networking solution to warrant the quality of the solution.
* Consider which subsystems and protocols are needed and readily available  and identify which parts of the solution are missing and must be developed these
* Build the complete solution for the Wi-Fi network and test and validate the integrated system in an operational network.
* Discuss the technical concepts, considerations and choices with technical experts and potential users to work toward a solution that is optimised from the perspective of the technology and the market.

### Scheme of the setup

This is the scheme of our setup, which includes a separate control and data planes:

![Scheme of the setup](https://github.com/Wi5/odin-wi5/blob/master/pictures/Scheme_setup_Wi-5_v3.png)

### Supported routers

We are using the next routers, which run with ath9k driver:

* **Netgear R6100**. More information https://wiki.openwrt.org/toh/netgear/netgear_r6100. You have the `.bin` file to flash the router [here](https://github.com/Wi5/odin-wi5/tree/master/bin%20files%20to%20flash%20in%20the%20routers/Netgear%20R6100)

* **TP-Link AC1750 v2** routers (Archer C7). More information: https://wiki.openwrt.org/toh/tp-link/archer-c5-c7-wdr7500. You have the `.bin` file to flash the router [here](https://github.com/Wi5/odin-wi5/tree/master/files%20to%20flash%20in%20the%20routers/TP_LINK_AC1750_v2)

* **TP-Link TL-WR1043ND**. For more information please visit: https://wiki.openwrt.org/toh/tp-link/tl-wr1043nd

* **TP-Link TL-WDR4300**. For more information please visit: https://wiki.openwrt.org/toh/tp-link/tl-wdr4300

We are connecting to them an extra WiFi interface: the USB **TP-Link TL-WN722N** (also uses ath9k driver). Some of the experiences we are adding here may only be valid for this particular hardware, and may require an adaptation before being useful for other hardware.

The datasheet of TP-Link TL-WN722N is available here http://www.tplink.com/resources/document/datasheet/TL-WN722N_ds.zip

The aim of the extra WiFi interface is to monitor the wireless environment.

## References

You can find some information and results in this research paper. Please refer to it if you are using this software: Luis Sequeira, Juan Luis de la Cruz, Jose Ruiz-Mas, Jose Saldana, Julian Fernandez-Navajas, Jose Luis Almodovar, "[Building an SDN Enterprise WLAN Based on Virtual APs](http://diec.unizar.es/~jsaldana/personal/letter_handoff_2016.pdf)," IEEE Communications Letters, vol. 21, no. 2, pp. 374-377, Feb. 2017. doi [10.1109/LCOMM.2016.2623602](http://dx.doi.org/10.1109/LCOMM.2016.2623602).

The system is described in the following Masters' thesis:
http://lalithsuresh.files.wordpress.com/2011/04/lalith-thesis.pdf

You may find some information in this article:
https://www.usenix.org/system/files/conference/atc14/atc14-paper-schulz_zander.pdf

And this is a presentation:
https://www.usenix.org/conference/atc14/technical-sessions/presentation/schulz-zandery