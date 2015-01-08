# **Setup**

## **Establish serial communications**
* Jetson has a DB9 serial port on one side of the dev board. This port is used for communication with the device in u-boot as well as bootlogs.
* Connect a NULL modem + Serial to USB adapter to DB9 serial port(orange)
* Open minicom on the host
* $ sudo minicom -s --device /dev/ttyUSB0 --baudrate 115200
* Confirm hardware settings: 115200 8N1
* Select "Exit"

## **Bootlogs**
`U-Boot SPL 2014.10-rc3-00414-g5017b7f (Oct 10 2014 - 15:50:54)`


`U-Boot 2014.10-rc3-00414-g5017b7f (Oct 10 2014 - 15:50:54)`

`TEGRA124`
`Board: NVIDIA Jetson TK1`
`I2C:   ready`
`DRAM:  2 GiB`
`MMC:   Tegra SD/MMC: 0, Tegra SD/MMC: 1`
`*** Warning - bad CRC, using default environment`

`In:    serial`
`Out:   serial`
`Err:   serial`
`No reboot-mode found`
`Net:   Net Initialization Skipped`
`No ethernet found.`
`Hit any key to stop autoboot:`

## **Android_For_Jetson NVFlash Package**
Before Android development can begin on the Jetson TK1, the internal MMC needs to be re-partitioned and a new bootloader flashed. This process is accomplished by using an NVFlash package.

