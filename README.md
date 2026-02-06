# ZuluSCSI® Pico HD50 pin OSHW edition

ZuluSCSI® Pico CEN50 OSHW is a KiCad 9 OSHW reimplementation derived from the [SCSIknife Pocket](https://github.com/Siliconinsid/SCSIknifePocket) design, as designed by [Antoine Bercovici](https://github.com/Siliconinsid/SCSIknifePocket) in Adobe Illustrator.

ZuluSCSI Pico HD50 is an extremely compact SCSI disk drive emulator designed to be plugged externally to a computer or SCSI enabled device's 50-pin Centronics connector, without need for a cable.

# Hardware

ZuluSCSI® Pico HD50 requires 5.0VDC ± 0.5V which can be supplied by the SCSI termination or USB-C.

# Firmware

ZuluSCSI® Pico HD50 is runs ZuluSCSI™ Pico firmware.
As such, flashing instructions can be found [there](https://github.com/ZuluSCSI/ZuluSCSI-firmware?tab=readme-ov-file#programming--bootloader)

To update the firmware, press and hold the “Bootloader” S1 button before plugging in the USB C connection to a computer. The device will appear as a drive on the desktop. Drop the new firmware file in `.uf2` format on the disk and the ZuluSCSI Pico will automatically update and disconnect itself upon completion. 

# License and disclaimer

SCSIknife Pocket is based on ZuluSCSI™ Pico OSHW, which can be found here:
* [ZuluSCSI® Pico OSHW](https://github.com/ZuluSCSI/ZuluSCSI-Pico-OSHW)
* [ZuluSCSI® Firmware](http://github.com/ZuluSCSI/ZuluSCSI-firmware)

ZuluSCSI is a registered trademark of Rabbit Hole Computing.

ZuluSCSI Pico HD50 SCSIknife Pocket inherits the CERN-OHL-S-2.0 license from ZuluSCSI Pico/SCSIKnife Pocket

See [license.txt](LICENSE.txt)

