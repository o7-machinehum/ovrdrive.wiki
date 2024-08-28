# Ovrdrive User Manual
Ovrdrive is a purpose-built security-focused USB drive. If the user doesn't plug it in three times rapidly, the drive will appear completely blank. It is entirely open source, and all the tools used to build it are open source.

## Normal Operation
You don't need to do anything special to use the device when you first get it, plugging it in normally it will appear broken, but if you plug it in three times rapidly it will show up. All devices are formatted to FAT32, but of course you can use whatever partition scheme you want.

## Self Destruct Operation
As outlined in the video and crowdsupply campaign, I couldn't get a reliable self destruction with the device, but I left the heating functionality in. This effectvly reverses the polaroty to the flash memory and gets it really hot. It has destroyed a few flash chips in my experiance, but it's just not reliable. It will reach ~100C, so you can add you own thermite or whatever to cause an ignition.

To enable this you need to strike a trac

## Source Code
I was a little short on board space, so I chose the ATTiny25 because I didn't have space for a 5V->3.3V regulator. It's certainly not the most advanced chip, but it does the trick. Here is the [link to the source code](https://github.com/o7-machinehum/ovrdrive/tree/master/fw). All further information is documented in the readme there.

## Lore
Please note some of the earlier videos might not have the most up to date information.

* Video 1: https://youtu.be/Wrcy6ySjSu8?si=9GEo7nu5fDpfaNl7
* Video 2: https://youtu.be/bSXyIPVIJgU?si=NoG_ohh2U2mioLyX
* Video 3: https://youtu.be/LD9e73BYAnI?si=rrVseKIEaWX1FuUP
* Video 4: https://youtu.be/L5e6_1wLscs?si=woLQ4elrf_f-ifpV
