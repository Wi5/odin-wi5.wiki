Different applications can run in the controller. To activate or de-activate them, you have to put their name(s) in the [`poolfile`](https://github.com/Wi5/odin-wi5-controller/blob/master/poolfile) of the controller.

They can be found in the [applications directory](https://github.com/Wi5/odin-wi5-controller/tree/master/src/main/java/net/floodlightcontroller/odin/applications) of the controller.

Some examples are:

* `HandoverMultichannel.java`: It is able to make a kind of ping-pong of a STA between two APs. A period is defined, and the STAs periodically make a seamless handoff between the APs, as long as the minimum power threshold is accomplished.

* [`MobilityManager.java`](https://github.com/Wi5/odin-wi5/wiki/Application-MobilityManager.java): It uses the statistics for selecting the best suited AP for each STA. If the STAs move, this application is in charge of making the decision about the best suited AP for each of them. The entity that starts the handoff is the origin AP, when it "feels" that the STA is going away.

* `OdinMobilityManager.java`: It is an old version of MobilityManager.java. The entity that starts the handoff is the destination AP, when it feels a new STA approaching. It only works if the APs are in the same channel.

* `ShowStatistics.java`: It gets the statistics from the APs, and periodically shows them by the screen of the controller.

* `SimpleLoadBalancer.java`: It makes a distribution of the STAs between the APs. In principle, it uses a round-robin algorithm. It works with APs in the same channel.

* `FlowDetectionManager.java`: It gets the information from the [detection agent](https://github.com/Wi5/odin-wi5-flow-detection) and shows it by the screen of the controller.

* [`ShowMatrixOfDistancedBs.java`](https://github.com/Wi5/odin-wi5/wiki/Application-ShowMatrixOfDistancedBs.java): It builds a matrix of the "distance" in dB between Wi-5 APs. During a time interval, each AP sends beacons with a special SSID, and the rest of APs hear them. They can then calculate the average signal level. Both things (sending and receiving) are performed by the auxiliary wireless interface.

* [`ShowScannedStationsStatistics.java`](https://github.com/Wi5/odin-wi5/wiki/Application-ShowScannedStationsStatistics.java): An AP uses its secondary interface to scan all the channels, and obtain all the frames heard, and their statistics. This is done with the auxiliary wireless interface.

## Some things to take into account

* Some applications have an initial period in which they are idle, in order to let you start the agents. For example, `MobilityManager.java` has a line `this.giveTime(30000);` which stops the application for 30 seconds before calling `init()`. You MUST start the agents during this period, or they will not participate in the application algorithms. 