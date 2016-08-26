This is a list of things that you must take into account before running Odin. Otherwise, it will not work.
* The **Odin SSID cannot have CAPITAL letters**.

* You must specify **the same port number for the openvswitch database** (default 6632) in two scripts running in the Agent: a) the `init_ovs.sh` script [of the Agent](https://github.com/Wi5/odin-wi5-agent/blob/master/scripts_start_ap_odin), `TCP_PORT_OVS_DBASE=6632` ; b) the `init_cli.sh` script [of the Agent](https://github.com/Wi5/odin-wi5-agent/blob/master/scripts_start_ap_odin), in this line `TCP_PORT_OVS_DBASE=6632`.

* Each AP has a datapath ID. You can find it in the `init_ovs.sh` script [of the Agent](https://github.com/Wi5/odin-wi5-agent/blob/master/scripts_start_ap_odin). **If two APs have the same DPID, Odin will not work**.

* You must specify **the same SSID** in two places: a) `NETWORK` parameter in the [Odin Controller](https://github.com/Wi5/odin-wi5-controller/blob/master/poolfile) `poolfile`; b) the `.cli` file running in the Agent, generated [with this script](https://github.com/Wi5/odin-wi5-agent/blob/master/agent-click-file-gen.py).

* You must specify **the same wi-fi channel number** in two places: a) the `.cli` file running in the Agent, generated [with this script](https://github.com/Wi5/odin-wi5-agent/blob/master/agent-click-file-gen.py); b) the file `/etc/config/wireless` of the AP.

* You must specify **the same Odin UDP socket port** (default 2819) in two places: a) the `.cli` file running in the Agent, generated [with this script](https://github.com/Wi5/odin-wi5-agent/blob/master/agent-click-file-gen.py); b) the `src/main/resources/floodlightdefault.properties` [file](https://github.com/Wi5/odin-wi5-controller/blob/master/src/main/resources/floodlightdefault.properties), line `net.floodlightcontroller.odin.master.OdinMaster.masterPort = 2819`

* In the Agent, you must create a monitor device (e.g. `mon0`) in addition to the wireless device (e.g. `wlan0`), but both interfaces must be up during Odin operation. The reason is that a device in monitor mode does not send layer-2 ACKs.