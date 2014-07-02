# Analysis
To analyse the USB protocol and the data exchanged by the scale, a scale Beurer
BF 480 USB was used.

The data were sniffed using a Linux box with [usbmon](https://www.kernel.org/doc/Documentation/usb/usbmon.txt)
and a [Oracle VM VirtualBox](https://www.virtualbox.org/) with a running copy of
Windows&reg; XP and the Beurer HealthManager from Beurer.

An extract from the usbmon is the following:
```
ffff88006198ee40 2180364789 S Co:1:003:0 s 21 09 0300 0000 0008 8 = 10000000 00000000
ffff88006198ee40 2180376856 C Co:1:003:0 0 8 >
ffff880082f0c740 2180416884 C Ii:1:003:1 0:8 8 = 03720370 036e0367
ffff880082f0c740 2180417205 S Ii:1:003:1 -115:8 8 <
ffff880082f0c740 2180424931 C Ii:1:003:1 0:8 8 = 0369036d 036c036d
...
```

## USB protocol
When connect to the PC, the scale have Vendor ID `0x04d9` and Product ID `0x8010`.

The download of the data are requested by the host sending this USB _control transfer_ sequence:
`Co:1:003:0 s 21 09 0300 0000 0008 8 = 10000000 00000000`.

The data in the request are:
* `Co`: Control (from Host to Device)
* `1`: USB Bus
* `003`: USB Device
* `0`: USB Endpoint
* `s`: setup flag
* `21`: bmRequestType - _Output endpoint_ (host-to-device), _Class request type_ and _Interface recipient_
* `09`: bRequest - HID set report
* `0300`: wValue
* `0000`: wIndex
* `0008` and `8`: wLength
* `10000000 00000000`: data packet

After this _control transfer_, the scale start to send all data with the _interrupt transfer_ in chunk of 8 bytes for a total of 8192 bytes.

## Exchanged data