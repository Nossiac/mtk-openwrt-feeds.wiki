## First Of All

1. **MediaTek's WiFi drivers does not follow the mac80211 architecture**. 

3. **MediaTek's WiFi drivers does not honor OpenWrt's "uci" command as well as "/etc/config/wireless" configuration.**

2. **IMPORTANT**: The following modules/packages should be disabled/removed before using mediate drivers, otherwise your system may run into various bugs, even kernel crashes.

	- rt2x00
	- mt76
	- cfg80211
	- mac80211
	- wpad
	- supplicant

