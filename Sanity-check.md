This is a list of things that you must take into account before running Odin. Otherwise, it will not work.
* The **Odin SSID cannot have CAPITAL letters**.
* Each AP has a datapath ID. You can find it in `init_ovs.sh` script of the Agent. **If two APs have the same DPID, Odin will not work**.
* You must specify **the same SSID** in two places: a) the Odin Controller `poolfile`; b) the `.cli` file running in the Agent.
* You must specify **the same wi-fi channel number** in two places: a) the `.cli` file running in the Agent; b) the file `/etc/config/wireless` of the AP.
* You must specify **the same Odin UDP socket port** (default 2819) in two places: a) the `.cli` file running in the Agent; b) the `floodlightdefault.properties` file, `net.floodlightcontroller.odin.master.OdinMaster.masterPort = 2819`
* You must specify **the same port number for the openvswitch database** (default 6632) in two scripts running in the Agent: a) the `init_ovs` file `ovs-vsctl --db=tcp:192.168.1.5:6632 add-port br0 ap`; b) the `init_cli` file 