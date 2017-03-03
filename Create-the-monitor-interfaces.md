[UNDER CONSTRUCTION]

You need two interfaces in monitor mode: `mon0`, which will be used for creating the AP functionalities, and `mon1`, which is used for scanning in other channels.

Some wireless routers have more than an internal wireless card (one can be for 2.4 GHz and the other for 5 GHz).

You can follow these steps:

- Delete your `/etc/config/wireless` file (you can change its name to `wireless.bak`.

- Restart your wireless router and it will re-create the `/etc/config/wireless` file.

- Identify the interfaces. You can use the `$ iw list` command. In principle, `wlan0` corresponds to `phy0`, `wlan1` corresponds to `phy1` and so on. You need two interfaces 