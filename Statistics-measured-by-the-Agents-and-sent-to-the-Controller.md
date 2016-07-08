A set of statistics gathered by each of the agents is forwarded to the controller.

You can see them if you run the Controller application [ShowStatistics.java](https://github.com/Wi5/odin-wi5-controller/blob/development/src/main/java/net/floodlightcontroller/odin/applications/ShowStatistics.java)

The code of the agent was added [in these commits](https://github.com/Wi5/odin-wi5-agent/commit/0be52ae3179eb39848fe0cc86b47c5aed3d4e065#diff-beb2617f620d4703253c94a8f2584e14)

## Initial and final timestamps
All the statistics are collected during an **interval** between **init time** and **end time**, both in seconds

      init time: " + vals_entry_rx.getValue().get("first_received") + " sec"
      end time: " + vals_entry_rx.getValue().get("last_received") + " sec"
      (...)
      init time: " + vals_entry_tx.getValue().get("first_received") + " sec"
      end time: " + vals_entry_tx.getValue().get("last_received") + " sec"

### Number of packets received/sent during the interval

It is calculated this way in the agent:

      num packets: " + vals_entry_rx.getValue().get("packets")
      (...)
      num packets: " + vals_entry_tx.getValue().get("packets")

It is obtained this way in the controller:






### Average rate of the packets received/sent during the interval

It is calculated this way in the agent:


It is obtained this way in the controller:

      avg rate: " + vals_entry_rx.getValue().get("avg_rate") + " kbps"
      (...)
      avg rate: " + vals_entry_tx.getValue().get("avg_rate") + " kbps"

### Average signal level of the packets received/sent during the interval

It is calculated this way in the agent:


It is obtained this way in the controller:

      avg signal: " + vals_entry_rx.getValue().get("avg_signal") + " dBm"
      (...)
      avg signal: " + vals_entry_tx.getValue().get("avg_signal") + " dBm"


### Average length (at IP level) of the packets received/sent during the interval

It is calculated this way in the agent:

      stat._avg_len_pkt = stat._avg_len_pkt + ((stat._len_pkt - stat._avg_len_pkt)/stat._packets); // length in bytes
      (...)

It is obtained this way in the controller:

      avg length: " + vals_entry_rx.getValue().get("avg_len_pkt") + " bytes"
      (...)
      avg length: " + vals_entry_tx.getValue().get("avg_len_pkt") + " bytes"


#### Air time consumed by these packets received/sent during the interval

It gives an idea of the air time this packet has consumed, i.e. the length in bits * the rate.

It is calculated this way in the agent:

      stat._air_time = stat._air_time + ((double)(8*stat._len_pkt) / (double)(stat._rate*500)); // time used by this packet (in ms)
      (...)


It is obtained this way in the controller:

      air time: " + vals_entry_rx.getValue().get("air_time") + " ms"				
      (...)
      air time: " + vals_entry_tx.getValue().get("air_time") + " ms"
