Welcome to the 6LoWPAN-based-Wireless-Sensor-Network wiki!

# 創一個可以支援6LoWPAN的Raspbian image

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


cd linux-rpi

sudo cp arch/arm/boot/dts/*.dtb /media/dennis/boot/
sudo cp arch/arm/boot/dts/overlays/*.dtb* /media/dennis/boot/overlays
sudo scripts/mkknlimg arch/arm/boot/zImage /media/dennis/boot/kernel7.img
*注意是kernel7.img

## Copy the modules
sudo cp -r .mods/lib/* /media/dennis/62ca0b6d-6291-4c40-b1fd-11bc291e4a38/lib

cd ../firmware
sudo rm -rf /media/dennis/62ca0b6d-6291-4c40-b1fd-11bc291e4a38/opt/vc
sudo cp -r hardfp/opt/* /media/dennis/62ca0b6d-6291-4c40-b1fd-11bc291e4a38/opt


WPAN tools
sudo apt-get install -y libnl-3-dev libnl-genl-3-dev wireshark dh-autoreconf

git clone https://github.com/linux-wpan/wpan-tools
cd wpan-tools

./autogen.sh
./configure CFLAGS='-g -O0' --prefix=/usr --sysconfdir=/etc --libdir=/usr/lib
make

sudo make install

## drive DHT11 module

git clone https://github.com/adafruit/Adafruit_Python_DHT.git

sudo apt-get install -y build-essential python-dev python-openssl
cd Adafruit_Python_DHT
sudo python setup.py install

cd examples     //前往範例資料夾
sudo ./AdafruitDHT.py 11 4    //執行測試程式

## 建立lowpan

touch lowpan_.sh
sudo chmod +x lowpan_.sh
nano lowpan_.sh

#!/bin/bash
sudo ip link add link wpan0 name lowpan0 type lowpan
sudo iwpan dev wpan0 set pan_id 0xbeef
sudo iwpan dev wpan0 set short_addr 0x000
sudo ip link set wpan0 up
sudo ip link set lowpan0 up
sudo ip address add fdfb:b737:a075:2::/64 dev lowpan0
sudo ip -6 route add default via fdfb:b737:a075:2:: dev lowpan0

## 開機時啟動

sudo nano ~/.config/lxsession/LXDE-pi/autostart
@/home/pi/lowpan_5.sh

## 開機時自動執行python 
@/usr/bin/python /home/pi/udp_broker.py
