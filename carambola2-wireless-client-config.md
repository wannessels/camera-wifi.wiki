###carambola2-specific
connect mini-usb
use putty -> serial -> COMxxx (see device manager), 115200

###"openwrt config
_/etc/config/network_
```
config interface 'wifi'
        option proto 'dhcp'
```

_/etc/config/wireless_
```
config wifi-device  radio0
        # option disabled 1
config wifi-iface
        option device   radio0
        option network  wifi
        option mode     sta
        option ssid     **********
        option encryption psk2
        option key      **********

```

`reboot`
`ifconfig`
