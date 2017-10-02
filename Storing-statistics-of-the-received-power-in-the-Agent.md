Using the option `CAPTURE_MODE` in the `.cli` file (setting it to `1`), two files will be generated in the Agent, one for each interface (`mon0` and `mon1`), storing radiotap statistics.

Using the option `MAC_CAPTURE`, you can define a mask in order to only monitor some STAs in the wireless interface e.g. `60:E3:27:4F:C7:AA`. If you want to capture all the traffic, just use `FF:FF:FF:FF:FF:FF`.

This is the format of the file you will obtain:

```
Time(sec);Src;Dst;Bssid;Seq;Rate(Mbps);RadioTapPowerLevel;
1505918409,463767559;00:1D:E0:BF:86:45;00:1B:B3:BF:86:45;00:80:C8:3C:BF:7B;3104;54;206;
1505918409,480170868;00:1D:E0:BF:86:45;00:1B:B3:BF:86:45;00:80:C8:3C:BF:7B;3105;54;204;
(...)
```

Each row corresponds to a frame. These are the parameters:
* Time (sec): A timestamp.
* Src: Source MAC address.
* Dst: Destination MAC address.
* Bssid: BSSID.
* Seq: Sequence number.
* Rate (Mbps): Wireless rate
* RadioTapPowerLevel: Power level in RadioTap header, value showed as dBm + 256
