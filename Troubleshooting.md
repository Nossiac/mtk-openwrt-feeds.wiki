### 1. the driver complains that some files were missing.

The driver usually loads 2 files during runtime.

* **mt76xx.dat** This is called "profile", which is actually the runtime configuration file for wifi driver. It has a list of "Key=Value" inside. If you build the module using **feeds**, the file will be ready, or you need to create one yourself.
* **e2p.bin / eeprom.bin**  This is a small binary file that contains a lot of HW parameters for the wifi chip. Usually the data is saved in a "flash" partition named "factory" on your device. It should be provided by the manufacture. You can extract it using `dd` and put the file under "/lib/firmware" as the driver hint.

### 2. No wireless network can be found.
There are a lot of possibilities, you can dig some useful info following these steps:

* `lsmod | grep mt`, Check if driver loaded successfully.
* `ifconfig -a`, check if wireless interface created successfuly.
* `iwconfig` or `iw`, check if your SSID is there, otherwise the driver is not configured properly. Noe that `iwconfig` is a command from "**wireless-tools**" package, which is not selected by default.
* Check if you configured the SSID as "hidden".
* Check if the wifi is working on a channel that your device does not support.

### 3. My device cannot get an IP address.

OpenWrt's DHCP serves "br-lan“ only, make sure you added the wireless interface into ”br-lan".

	brctl addif br-lan ra0

This step is automatically done in **mtk-luci-plugin**.