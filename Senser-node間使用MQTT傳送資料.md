# 安裝MQTT套件

## sensor node

IPv6 address : fdfb:b737:a075:2::1

* 安裝MQTT client - [Eclipse Paho MQTT](https://pypi.python.org/pypi/paho-mqtt/1.3.0)

`sudo pip install paho-mqtt`

[source code](https://github.com/dennis1487/6LoWPAN-based-Wireless-Sensor-Network/blob/master/sensor_node.py)

## broker

IPv6 address : fdfb:b737:a075:2::8

* 安裝MQTT server - [Eclipse Mosquitto](https://mosquitto.org/)

`sudo apt-get install mosquitto`

輸入`mosquitto -d`開機時便在背景執行MQTT server

[source code](https://github.com/dennis1487/6LoWPAN-based-Wireless-Sensor-Network/blob/master/broker.py)

## border router

IPv6 address : fdfb:b737:a075:2::9

* 安裝 MQTT client & server

`sudo pip install paho-mqtt`

`sudo apt-get install mosquitto`

### 使用[gspread](https://pypi.python.org/pypi/gspread)將資料傳送至Google試算表

#### Guide

[使用Python上傳資料到Google試算表](https://sites.google.com/site/zsgititit/home/python-cheng-shi-she-ji/shi-yongpython-shang-chuan-zi-liao-daogoogle-shi-suan-biao)

* 安裝gspread & oauth2client

`sudo pip install gspread oauth2client`

[gspread API](https://gspread.readthedocs.io/en/latest/#)

[source code](https://github.com/dennis1487/6LoWPAN-based-Wireless-Sensor-Network/blob/master/drone.py)

