Welcome to the 6LoWPAN-based-Wireless-Sensor-Network wiki!

# 創建支援6LoWPAN的Raspbian image

利用IEEE 802.15.4的RF Transceiver以及Linux軟體架構實作lowpan adaptation來實現6LoWPAN協定，不過Linux目前只支援部分IEEE 802.15.4功能，coordinator相關功能如還無法實現([BUD17-120 - Linux-wpan- IEEE 802.15.4 and 6LoWPAN in the Linux Kernel](http://connect.linaro.org.s3.amazonaws.com/bud17/Presentations/BUD17-120%20-%20Linux-wpan-%20IEEE%20802.15.4%20and%206LoWPAN%20in%20the%20Linux%20Kernel.pdf))。

#### Guide

[How to install 6LoWPAN Linux Kernel on Raspberry Pi](https://github.com/RIOT-OS/RIOT/wiki/How-to-install-6LoWPAN-Linux-Kernel-on-Raspberry-Pi#getting-and-installing-raspbian)

[Create a generic Raspbian image with 6LoWPAN support](https://github.com/RIOT-Makers/wpan-raspbian/wiki/Create-a-generic-Raspbian-image-with-6LoWPAN-support)

#### 硬體與環境需求
1. Raspberry Pi 3
2. [openlabs Raspberry Pi 802.15.4 radio](http://openlabs.co/OSHW/Raspberry-Pi-802.15.4-radio)
3. Linux OS (Debian)

## 1. 安裝raspbian image
* 到Raspberry Pi官網下載最新的[image](https://www.raspberrypi.org/downloads/raspbian/)並安裝

#### Guide

[INSTALLING OPERATING SYSTEM IMAGES ON LINUX](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)

`sudo dd bs=4M if=<image路徑> of=/dev/<裝置名稱> conv=fsync`

* 安裝完後將SD卡插入Raspberry Pi並開機

`sudo raspi-config`啟用SSH和SPI功能

* 更新Raspbian

`sudo apt-get update`

`sudo apt-get upgrade`

## 2. Device Tree Overlay
Device tree是用來描述Linux系統硬體的樹狀資料結構，可以讓作業系統知道有哪些周邊裝置，openlabs Raspberry Pi 802.15.4 radio使用的晶片是AT86RF233，Raspbian已有AT86RF233的overlay(`/boot/overlays/at86rf233-overlay.dtb`)

* 啟用openlabs Raspberry Pi 802.15.4 radio

在`/boot/config.txt`最底下輸入`dtoverlay=at86rf233`

## 3. New Kernel
為了使Raspbian支援6LoWPAN，我們必須重新編譯核心，加入我們需要的功能。

* 在Linux電腦上用GCC做cross-compile
`sudo apt-get install build-essential`

* 到Raspberry Pi官方[github](https://github.com/raspberrypi/linux)下載最新kernel

`git clone https://github.com/raspberrypi/linux.git`

同時下載最新的firmware

`git clone https://github.com/raspberrypi/firmware.git`

* Configure the Kernel

`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2709_defconfig`

`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig`

啟用
Networking support

--> Networking options

--> IEEE Std 802.15.4 Low-Rate Wireless Personal Area Networks support

* Build Kernel and Modules

`CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm make zImage modules dtbs -j4`

`CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm INSTALL_MOD_PATH=.mods make modules_install`

* 將modules複製到SDCard(Raspbian)

`cd linux-rpi`

`sudo cp arch/arm/boot/dts/*.dtb /media/<username>/boot/`

`sudo cp arch/arm/boot/dts/overlays/*.dtb* /media/<username>/boot/overlays`

`sudo scripts/mkknlimg arch/arm/boot/zImage /media/<username>/boot/kernel7.img`

`sudo cp -r .mods/lib/* /media/<username>/<SDCardpatitionname>`

* 複製firmware

`cd ../firmware`

`sudo rm -rf /media/<username>/<SDCardpatitionname>/opt/vc`

`sudo cp -r hardfp/opt/* /media/<username>/<SDCardpatitionname>/opt`

## 5. WPAN tools
使用[WPAN tools](http://wpan.cakelab.org/#_how_to_8217_s)操作openlabs Raspberry Pi 802.15.4 radio

* 安裝WPAN tools

`sudo apt-get install dh-autoreconf`

`git clone https://github.com/linux-wpan/wpan-tools`

`cd wpan-tools`

`./autogen.sh`

`./configure CFLAGS='-g -O0' --prefix=/usr --sysconfdir=/etc --libdir=/usr/lib`

`make`

`sudo make install`

## 6. 開機自動建立lowpan

`touch lowpan_.sh`

`sudo chmod +x lowpan_.sh`

`nano lowpan.sh`

#!/bin/bash

sudo ip link add link wpan0 name lowpan0 type lowpan

sudo iwpan dev wpan0 set pan_id 0x<id>

sudo iwpan dev wpan0 set short_addr 0x<addr>

sudo ip link set wpan0 up

sudo ip link set lowpan0 up

sudo ip address add fdfb:b737:a075:2::1/64 dev lowpan0

`sudo nano ~/.config/lxsession/LXDE-pi/autostart`

在最底下輸入`@/home/pi/lowpan.sh`