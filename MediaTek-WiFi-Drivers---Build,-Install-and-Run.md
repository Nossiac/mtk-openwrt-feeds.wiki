## Case 1: I got a OpenWrt workspace

If you already have a working OpenWrt/Lede workspace, this is recommended.

### 1. Install the feeds.
Add the following line into "feeds.conf.default" (You will find it under the top dir of your workspace).

	src-git mtk https://github.com/Nossiac/mtk-openwrt-feeds;lede-17.01

then execute:

	scripts/feeds update -f mtk
	scripts/feeds install -a -p mtk

### 2. Select the packages you need.

After installing the feeds, try "**make menuconfig**":

	make menuconfig

You should be able to see all MTK WiFi drivers listed under "**MTK Properties -> Drivers**". Select the driver that fit your device.

**mtk-luci-plugin** is also recommended, it provides web UI that has built-in support for basic operations on MTK's wifi drivers. You need to install LuCi first.

### 3. Build and Install

:-)

This won't be an issue, since you are already a pro.

### 4. Bring it up!

Please not that: **The driver will not run automatically**.
This is for safety purpose. These modules are only tested with one or two actual products. It may not fit your device and possibly crash your system.

We take 7603 as an example, to bring it up manually:

	modprobe mt7603.ko
	ifconfig ra0 up

The wireless network is now working.

### Extra notes

1. Some drivers (like mt7612, mt7615) may have different interface names, like "rai0" or "wlan". You can find it out by `ifconfig -a` after `modprobe`.

2. If you have installed the "**mtk-luci-plugin**", you can bring up the wireless network with a single click on the "**Reload**" button.

3. **mtk-luci-plugin** also provides a command line tool `/sbin/mtkwifi`, which is quite handy to use: `mtkwifi [reload|start|stop]`

4. If you want the driver to run automatically, the easiest hack would be overwriting `/sbin/wifi` with `/sbin/mtkwifi` from **mtk-luci-plugin**. If you are a pro hacker, you can write your own rcS script.

## Case 2: I just want to try it.

### Download the prebuilt modules you need.

First of all, find out your hardware/software info and check if corresponding wifi module is available here: [http://nossiac.com/download/mtk-wifi-ko/](http://nossiac.com/download/mtk-wifi-ko/)

For example, if you are using a MT7621 router with mt7603 WiFi chip, and your kernel is linux-4.4.112, then you are expecting this:
[http://nossiac.com/download/mtk-wifi-ko/mt7603-for-mt7621-linux-4.4.112.ko](http://nossiac.com/download/mtk-wifi-ko/mt7603-for-mt7621-linux-4.4.112.ko)

If your device has access to the Internet, that would be quite simple:

	wget http://nossiac.com/download/mtk-wifi-ko/mt7603-for-mt7621-linux-4.4.112.ko -O /tmp/mt7603.ko

If you want to use `modprobe`, please remeber to put the driver under `/lib/modules/<your-linux-version>/`

### Bring it up!

Simply:

	modprobe mt7603
	ifconfig ra0 up

The wireless network is now working.
