# **Setup**

## **Establish serial communications**
Jetson has a DB9 serial port on one side of the dev board. This port is used for communication with the device in u-boot as well as bootlogs.
* Connect a [NULL modem + Serial to USB adapter](http://releases-ara-mdk.linaro.org/static/wiki-images/USB-Serial-NullModem.jpg) to [DB9 serial port(orange)](http://releases-ara-mdk.linaro.org/static/wiki-images/Ports.jpg)
* Open minicom on the host

    `$ sudo minicom -s --device /dev/ttyUSB0 --baudrate 115200`
* Confirm hardware settings: 115200 8N1
* Select "Exit"

## **Bootlogs**
    U-Boot SPL 2014.10-g7f47e9c (Jan 26 2015 - 12:00:09)
    
    U-Boot 2014.10-g7f47e9c (Jan 26 2015 - 12:00:09)

    TEGRA124
    Board: NVIDIA Jetson TK1
    I2C:   ready
    DRAM:  2 GiB
    C:   Tegra SD/MMC: 0, Tegra SD/MMC: 1
    *** Warning - bad CRC, using default environment

    In:    serial
    Out:   serial
    Err:   serial
    Checking for recovery ...
    ..
    No reboot-mode found
    Net:   Net Initialization Skipped
    No ethernet found.
    Hit any key to stop autoboot:

## **Android_For_Jetson NVFlash Package**
Before Android development can begin on the Jetson TK1, the internal MMC needs to be re-partitioned and a new bootloader flashed. This process is accomplished by using an NVFlash package.

## **Contents of the Android_for_Jetson NVflash package**
* New u-boot bootloader based on version 2014.10. Additions include:
    * configure for loading an Android boot.img from either the LNX (boot) or SOS (recovery) partitions depending on boot mode.
    * Android boot.img can contain a dtb binary in 3rd page aligned slot
    * Fastboot is configured. To enter fastboot mode, use serial connection and interrupt the boot-up. Enter "fastboot" at the prompt.
    * On the host, use "fastboot oem recovery" to enter Android recovery.
* Android recovery included is "Team Win Recovery Project" (TWRP). This is a GUI recovery and a mouse (connected to the main USB port) can be used for navigation. For more information on Team Win Recovery Project see here: [http://teamw.in/project/twrp2](http://teamw.in/project/twrp2)
* The kernel for this project is based on Google's kernel/tegra android-tegra-3.10 branch found here:[https://android.googlesource.com/kernel/tegra/+/android-tegra-3.10](https://android.googlesource.com/kernel/tegra/+/android-tegra-3.10)
* The Android OS uses no Nvidia HW acceleration (currently). This initial version was made for development purposes only.

## **Instructions for using the NVflash package**
* [Download Latest Ara Android NVflash package for Jetson](http://releases-ara-mdk.linaro.org/jetson-5.0.0-open) (filename: nvidia-jetson-ara-android-*.tgz)
* Extract *.tar.gz files to a directory on the host
* cd \<location of extracted files\>
* Connect Linux host to [Micro USB (purple)](http://releases-ara-mdk.linaro.org/static/wiki-images/Ports.jpg)
* Make sure [12 Volt power adapter is connected](http://releases-ara-mdk.linaro.org/static/wiki-images/Power.jpg) **(and NEVER use this power adapter on ANY other dev board!!)**
* Power on Jetson while holding ["Force Recovery" button and then pressing "Power" button](http://releases-ara-mdk.linaro.org/static/wiki-images/Power-and-Force-Recovery-Buttons.png)
* Use the NVFlash package

    `$ sudo ./runme.sh`

    This process will take 1-2 minutes to complete and then an automated reboot will occur.  You should see the following message on the host:

    `The target ardbeg has been flashed successfully`

    After the reboot, the device should boot into Android OS.  **During reboot you may see warnings about "Unable to mount Ara on Jetson". These can safely be ignored.**

## **Instructions for flashing NVIDIA vendor fastboot image [OPTIONAL]**

(enables hardware support in Android for graphics and codecs)

* [Download the NVIDIA vendor fastboot image for hardware support](http://releases-ara-mdk.linaro.org/jetson-5.0.0-open) (filename: nvidia-jetson-vendor-*.tgz)
* Extract the .tgz file to a directory on the host
* cd \<location of the extracted shell script\>
* Run the shell script and use space to view the licensing agreement.
* If you accept the agreement, enter “I ACCEPT” to complete the vendor.img extraction.
* There should now be a vendor.img file in the same directory.
* Follow the instructions under "[[Flashing new partitions to the device using fastboot|Build-and-Boot-Instructions-for-Jetson-reference-platform#flashing-new-partitions-to-the-device-using-fastboot]]" to place Jetson in fastboot mode.
* Use fastboot to flash the vendor.img to the device using the following command on the host

    `$ fastboot flash VNR vendor.img`

    **NOTE: A vendor.img file is generated as a part of the Ara Android build.  If flashed, your device will revert to software rendering for graphics.  If this was not desired, then repeat these steps.**

## **Building the reference code**
* Initialize the Android build environment on your host machine as described [here](http://source.android.com/source/initializing.html).  Project Ara Android uses the repo branch: projectara-spiral2-5.0.0 (included in commands below).
* Make sure to set your git user name and email via the following commands:

    `$ git config --global user.email "you@example.com"`

    `$ git config --global user.name "Your Name"`
* Setup the code as mentioned below:

    `$ mkdir mydroid-ara`

    `$ cd mydroid-ara`

    `$ repo init -u http://git-ara-mdk.linaro.org/platform/manifest.git -b projectara-spiral2-5.0.0`

    `$ repo sync -j8`

    `$ source build/envsetup.sh`

    `$ lunch jetson-eng`

    `$ make -j16`

    At the end of this build, there will fastboot flashable .img files located in the $OUT directory.

* To build an OTA package:

    `$ make -j16 otapackage`

    At the end of this build, there will be a .zip file in the $OUT directory.   Use this file for the “Flashing OTA packages” section.

## **Flashing OTA packages**
* Copy the otapackage .zip file to a vfat formatted SD card and insert that card into Jetson
* Make sure you have a USB mouse connected to the [primary USB port](http://releases-ara-mdk.linaro.org/static/wiki-images/Ports.jpg)
* Power on the device normally using the [power button](http://releases-ara-mdk.linaro.org/static/wiki-images/Power-and-Force-Recovery-Buttons.png)
* Immediately *AFTER* pressing the power button, press the [force_recovery button](http://releases-ara-mdk.linaro.org/static/wiki-images/Power-and-Force-Recovery-Buttons.png), this triggers recovery mode. **If your device seems unresponsive: you *may* have pressed force_recovery too early (this causes the device to go into download mode). Try using the "reset" button, and then press force_recovery again (in the first 1-2 second of boot).**
* Once in recovery, use your mouse to navigate and select "Install" button
* Find the gray area for "Storage:" and make sure it says "Micro SDcard", if not click on it and select "Micro SDcard"
* Find the otapackage .zip file you copied to your SD card and click on it.
* Use the mouse to drag the blue arrow across the "Swipe to Confirm Flash" area to start the update
* Once complete, choose "Reboot"

## **Testing boot.img files without flashing**
* Confirm serial connection by following "Establish Serial Communications" instructions above
* Enter fastboot mode on the device by interrupting the autoboot delay

    `Tegra124 (Jetson TK1) # fastboot`
* From the host use "fastboot boot" to load your boot.img directly into memory and start

    `$ fastboot boot <location of boot.img>`

## **Flashing new partitions to the device using fastboot**
* Confirm serial connection by following "Establish Serial Communications" instructions above
* Enter fastboot mode on the device by interrupting the autoboot delay

    `Tegra124 (Jetson TK1) # fastboot`

* From the host use:

    `$ fastboot flash <partition name> <path to .img file>`

    **Be aware partitions are named differently on Nvidia devices:**
    Partition names / Descriptions
    * LNX: Boot partition
    * SOS: Recovery partition
    * APP: System partition
    * UDA: Userdata partition
    * CAC: Cache partition
    * VNR: Vendor partition (normally only flashed during the initial setup)

    Example: `$ fastboot flash LNX boot.img`

## **More Information about Jetson TK1**
* Hardware documentation portal: [http://developer.nvidia.com/embedded-computing](http://developer.nvidia.com/embedded-computing) (not Project Ara specific)
* Public / community portal: [http://elinux.org/Jetson_TK1](http://elinux.org/Jetson_TK1)

## **Known Issues**
* Android: None or stuttering HDMI Audio.  Use headphones for best results