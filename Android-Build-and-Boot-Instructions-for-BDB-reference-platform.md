Setup

Establish serial communications
Jetson has a DB9 serial port on one side of the dev board. This port is used for communication with the device in u-boot as well as bootlogs.
Connect a NULL modem + Serial to USB adapter to DB9 serial port(orange)
Open minicom on the host
$ sudo minicom -s --device /dev/ttyUSB0 --baudrate 115200
Confirm hardware settings: 115200 8N1
Select "Exit"

Bootlogs
U-Boot SPL 2014.10-rc3-00414-g5017b7f (Oct 10 2014 - 15:50:54)


U-Boot 2014.10-rc3-00414-g5017b7f (Oct 10 2014 - 15:50:54)

TEGRA124
Board: NVIDIA Jetson TK1
I2C:   ready
DRAM:  2 GiB
MMC:   Tegra SD/MMC: 0, Tegra SD/MMC: 1
*** Warning - bad CRC, using default environment

In:    serial
Out:   serial
Err:   serial
No reboot-mode found
Net:   Net Initialization Skipped
No ethernet found.
Hit any key to stop autoboot:

Android_For_Jetson NVFlash Package
Before Android development can begin on the Jetson TK1, the internal MMC needs to be re-partitioned and a new bootloader flashed. This process is accomplished by using an NVFlash package.

Contents of the Android_for_Jetson NVflash package
New u-boot bootloader based on version 2014.10rc3. Additions include:
configure for loading an Android boot.img from either the LNX (boot) or SOS (recovery) partitions depending on boot mode.
Android boot.img can contain a dtb binary in 3rd page aligned slot
Fastboot is configured. To enter fastboot mode, use serial connection and interrupt the boot-up. Enter "fastboot" at the prompt.
On the host, use "fastboot oem recovery" to enter Android recovery.
Android recovery included is "Team Win Recovery Project" (TWRP). This is a GUI recovery and a mouse (connected to the main USB port) can be used for navigation. For more information on Team Win Recovery Project see here: http://teamw.in/project/twrp2
The kernel for this project is based on Google's kernel/tegra android-tegra-3.10 branch found here:https://android.googlesource.com/kernel/tegra/+/android-tegra-3.10
The Android OS uses no Nvidia HW acceleration (currently). This initial version was made for development purposes only.

Instructions for using the NVflash package
Download Latest NVFlash package from Ara drive
Extract *.tar.gz files to a directory on the host
cd <location of extracted files>
Connect Linux host to Micro USB (purple)
Make sure 12 Volt power adapter is connected (and NEVER use this power adapter on ANY other dev board!!)
Power on Jetson while holding "Force Recovery" button and then pressing "Power" button
 
