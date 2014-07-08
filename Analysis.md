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
The data are composed by 10 blocks of 768 bytes and a last block of 512 bytes.

Each of the 10 blocks are the data for the measurements of an user. The last extra block contains user informations (birth date, height, sex and degree of activity), the counter of the measurements, the date and the time of the scale and some other bytes not yet decoded.

Each user block is composed by 6 block of 128 bytes that represents the 6 values for each measurement:
* weight
* % body fat
* % water
* % muscle
* date
* time

The values are encoded in unsigned word (2 bytes) and represent the values multiplied by 10:
* A value of `0x0368` for the weight represents a value of `87.2 Kg` (`0x0368` is `872` in decimal)
* A value of `0x0240` for the percentage of water represents a value of `57.6 %` (`0x0240` id `576` in decimal)

The date is encoded using 7 bits for the year (starting in 1920), 4 bits for the month and 5 bits for the day.
* A value of `0xbcc7` represents the date `2014-06-07`
* A value of `0xbcba` represents the date `2014-05-26`

The time is encoded using upper byte for the hour and lower byte for the minutes.
* A value of `0x1436` represents the time `20:54`
* A value of `0x0805` represents the time `8:05`
