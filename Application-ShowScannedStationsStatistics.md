The code is [here](https://github.com/Wi5/odin-wi5-controller/blob/Handover_Improvement/src/main/java/net/floodlightcontroller/odin/applications/ShowScannedStationsStatistics.java).

An AP uses its secondary interface to scan all the channels, and obtains all the frames heard, and their statistics. This information can then be used for different purposes e.g. before running a channel assignment algorithm.

This is done with the auxiliary wireless interface.

The output is like this (three agents scanning in channel 8):

```
[ShowScannedStationsStatistics] Scanning channel 8
[ShowScannedStationsStatistics] Request for scanning during the interval of  5000 ms in SSID *
[ShowScannedStationsStatistics] Agent: /192.168.1.13

[ShowScannedStationsStatistics]
[ShowScannedStationsStatistics] Agent: /192.168.1.13 in channel 8
	Station MAC: 00:19:E0:68:16:E0
		num packets: 3
		avg rate: 1000 kbps
		avg signal: -51.5490195999 dBm
		avg length: 42 bytes
		air time: 1.008 ms
		init time: 1497610021.134713550 sec
		end time: 1497610021.807581862 sec
		AP of client: none
		Channel of AP: none
		Code: non-Wi-5 Equipment
(...)
	Station MAC: 00:15:AF:E0:13:5A
		num packets: 3
		avg rate: 1000 kbps
		avg signal: -70 dBm
		avg length: 42 bytes
		air time: 1.008 ms
		init time: 1497610021.415346643 sec
		end time: 1497610021.504648633 sec
		AP of client: none
		Channel of AP: none
		Code: non-Wi-5 Equipment

[ShowScannedStationsStatistics]
[ShowScannedStationsStatistics] Agent: /192.168.1.15 in channel 8
	Station MAC: C0:C9:76:89:88:CE
		num packets: 1
		avg rate: 1000 kbps
		avg signal: -90 dBm
		avg length: 42 bytes
		air time: 0.336 ms
		init time: 1497610023.001125465 sec
		end time: 1497610023.001264462 sec
		AP of client: none
		Channel of AP: none
		Code: non-Wi-5 Equipment
(...)
	Station MAC: 84:16:F9:16:61:EE
		num packets: 70
		avg rate: 1000 kbps
		avg signal: -52.0263351977 dBm
		avg length: 111.885714286 bytes
		air time: 62.656 ms
		init time: 1497610017.985176666 sec
		end time: 1497610023.823606603 sec
		AP of client: none
		Channel of AP: none
		Code: non-Wi-5 Equipment

[ShowScannedStationsStatistics]
[ShowScannedStationsStatistics] Agent: /192.168.1.14 in channel 8
	Station MAC: 00:19:E0:68:16:E0
		num packets: 3
		avg rate: 1000 kbps
		avg signal: -50 dBm
		avg length: 42 bytes
		air time: 1.008 ms
		init time: 1497610021.135052241 sec
		end time: 1497610021.700429284 sec
		AP of client: none
		Channel of AP: none
		Code: non-Wi-5 Equipment
```