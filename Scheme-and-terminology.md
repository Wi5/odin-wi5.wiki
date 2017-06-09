## Scheme of the elements

This is a scheme of these elements, for the particular case of the router TP-Link AC1750 (note that the names of the network interfaces may change for other routers):

![Scheme of the different entities](https://github.com/Wi5/odin-wi5/blob/master/pictures/scheme_odin_controller%26AP_with_mon1_v4.png)

As you may observe, we have used different interfaces for the Data plane and the Control plane, in order to separate them.

### Scheme of our setup

This is the scheme of our setup, which includes a separate control and data planes:

![Scheme of the setup](https://github.com/Wi5/odin-wi5/blob/master/pictures/Scheme_setup_Wi-5_v3.png)

# Terminology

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