[UNDER CONSTRUCTION]

You must modify the `interfaces`, `firewall` and `wireless` configuration files of your router.

As an example, this is the internal scheme of the TP-Link AC1750 router:

![Scheme of the AC 1750 router](https://github.com/Wi5/odin-wi5/blob/master/pictures/TP-Link%20AC1750_with_mon1.png)

### Edit the content of `/etc/config/network` file

This is an example of what you have to put there. Note that `eth1.3` and `eth1.4` are not used in this case.

```
config interface 'loopback'
  option ifname 'lo'
  option proto 'static'
  option ipaddr '127.0.0.1'
  option netmask '255.0.0.0'

config interface 'lan1'
  option ifname 'eth1.1'
  option force_link '1'
  option proto 'static'
  option netmask '255.255.255.0'
  option ip6assign '60'
  option ipaddr '192.168.1.7'

config interface 'lan2'                    
  option ifname 'eth1.2'            
  option force_link '1'             
  option proto 'static'             
  option netmask '255.255.255.0'    
  option ip6assign '60'             
  option ipaddr '192.168.2.7'

config interface 'lan3'
  option ifname 'eth1.3'
  option proto 'static'
 
config interface 'lan4'
  option ifname 'eth1.4'
  option proto 'static'

config interface 'wan'
  option ifname 'eth0'
  option proto 'static'
  option netmask '255.255.255.0'
  option ipaddr 'x.y.x.t'
  option gateway 'x.y.z.254'
  option broadcast 'x.y.z.255'
  option dns 'a.b.c.d'

config switch
  option name 'switch0'
  option reset '1'
  option enable_vlan '1'
  option enable_learning '0'

config switch_vlan
  option vlan '1'
  option ports '2 0t'
  option device 'switch0'

config switch_vlan
  option vlan '2'
  option ports '3 0t'
  option device 'switch0'
 
config switch_vlan
  option vlan '3'
  option ports '4 0t'
  option device 'switch0'
 
config switch_vlan
  option vlan '4'
  option ports '5 0t'
  option device 'switch0'
 
config switch_vlan
  option vlan '5'
  option ports '1 6'
  option device 'switch0'
```

### Edit the content of the `/etc/config/firewall` file

This is an example.

```
config defaults
        option syn_flood        1
        option input            ACCEPT
        option output           ACCEPT
        option forward          ACCEPT
```

### Edit the content of  `/etc/config/wireless` file

This is an example.

**Note**. The channel number must be the same you put in the `.cli` script running in the agent.

**Note**. Do not use capital letters in the SSID.

```
config wifi-device 'radio0'
	option type 'mac80211'
	option hwmode '11ac'
	option path 'platform/qca955x_wmac'
	option htmode 'HT20'
	option txpower '30'
	option country 'US'
	option channel '1'

config wifi-iface
	option device 'radio0'
	option network 'lan'
	option mode 'ap'
	option encryption 'none'
	option ssid 'yourssidhere'
```

### Modify the boot configuration of the AP

In `/etc/rc.d`, you will have a link:

          S15openvswitch -> ../init.d/openvswitch

`S15` means that it is the 15th service to be initiated. This means that the AP, at boot time, will start `openvswitch`, taking the parameters from `/etc/config/openflow`.

This is an example of what you may find in `openflow`:

```
config 'ofswitch'
       option 'dp' 'dp0'
       option 'dpid' '000000000001'
       option 'ofports' 'eth1.1 eth1.3 eth1.4 eth1.5 wlan0 ap'
       option 'ofctl' 'tcp:x.y.z.t:6633'
       option 'mode'  'outofband'
```

Now, you must remove `openvswitch` from the boot, so remove the link:

        root@OpenWrt:/etc/rc.d# rm S15openvswitch

And also remove the DHCP server (`odhcpd)`:

        root@OpenWrt:/etc/rc.d# rm S35odhcpd
