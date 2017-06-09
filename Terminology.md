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