# Analysis
To analyze the USB protocol and the data exchanged by the scale, a scale Beurer
BF 480 USB was used.

The data were sniffed using a Linux box with [usbmon](https://www.kernel.org/doc/Documentation/usb/usbmon.txt)
and a [Oracle VM VirtualBox](https://www.virtualbox.org/) with a running copy of
Windows&reg; XP and the Beurer HealthManager from Beurer.

An extract from the usbmon is the following:
```
ffff88006198ee40 2180364789 S Co:1:003:0 s 21 09 0300 0000 0008 8 = 10000000 00000000
ffff880082f0c740 2180364804 S Ii:1:003:1 -115:8 8 <
ffff88006198ee40 2180376856 C Co:1:003:0 0 8 >
ffff880082f0c740 2180416884 C Ii:1:003:1 0:8 8 = 03720370 036e0367
ffff880082f0c740 2180417205 S Ii:1:003:1 -115:8 8 <
ffff880082f0c740 2180424931 C Ii:1:003:1 0:8 8 = 0369036d 036c036d
```

## USB protocol

## Exchanged data