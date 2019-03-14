## My device can't connect to my computer

#### WiFi LAN Connection
Please do the following settings:
* Use different IP address available on _Possible IP Addresses_ option;
* Make sure both device connect to the same network;
* Allow connection in Firewall setting;
* Turn off VPN on both sides;
* Turn off your mobile data connection on your phone.

#### USB connection
Please do the following settings:
* Make sure ADB is installed on your computer.
* Enable **USB Debugging** on your device.
* If the app still cannot be connected, run command `adb reverse tcp:8500 tcp:8500` on command prompt. Then run `adb reverse --list` to see if ADB connection established.
