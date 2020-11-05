# ATOM Lite

SKU:C008

![atom_lite_01](https://user-images.githubusercontent.com/7314973/97381643-e1144200-189f-11eb-977d-bd8586fae378.jpg)
![atom_lite_02](https://user-images.githubusercontent.com/7314973/97381649-e5405f80-189f-11eb-871c-5c051e690575.jpg)

* [ATOM Library](https://github.com/m5stack/M5Atom)

## Quick-Start

### Description
Atom Lite, which has a size of only 24*24mm, is a very compact development board in the M5Stack development kit series. It provides more GPIOs for user customization which is very suitable for embedded smart home devices and in making smart toys. The main control adopts the ESP32-PICO chip which comes integrated with Wi-Fi and Bluetooth technologies and has a 4MB of integrated SPI flash memory. Atom Lite board provides an Infra-Red LED, a RGB LED, buttons, and a HY2.0 interface. In addition, it can connect to external sensors and actuators through 6 GPIOs. The on-board Type-C USB interface enables rapid program upload and execution.

### Product Features

* ESP32-based
* RGB LED(SK6812)
* Programmable button
* Built-in Infra-red
* Extendable Pins & Holes
* Program Platform: Arduino、UIFlow

### Include

* 1x ATOM Lite

### Applications
* Internet of things terminal controller
* IoT node
* Wearable peripherals


### Specification
| Resources | Parameter |
| ----- | ----- |
| ESP32 | 240MHz dual core, 600 DMIPS, 520KB SRAM, Wi-Fi, dual mode Bluetooth |
| Flash | 4MB |
| Power Input | 5V @ 500mA |
| Port | TypeC x 1, GROVE(I2C+I/0+UART) x 1 |
| PIN Port | G19, G21，G22，G23，G25, G33 |
| RGB LED | SK6812 3535 x 1 |
| IR | Infrared transmission |
| Button | Custom button x 1 |
| Antenna | 2.4G 3D Antenna |
| Operating Temperature | 32°F to 104°F ( 0°C to 40°C ) |
| net weight | 3g |
| Gross weight | 12g |
| Product Size | 24 x 24 x 10 mm |
| Package Size | 24 x 24 x 10 mm |
| Case Material | Plastic ( PC ) |


### EasyLoader

EasyLoader is a concise and fast program writer, which has a built-in case program related to the product. It can be burned to the main control by simple steps to perform a series of function verification. Please install the corresponding driver according to the device type. M5Core host Please click here to view the CP210X driver installation tutorial, M5StickC/V/T/ATOM series can be used without driver)


Windows
Description:

Through the color-changing breathing light program, test whether the RGB LED and buttons are working properly.

### Peripherals Pin Map

| RGB Led | G27 |
| ----- | ----- |
| Btn | G39 |
| IR | G12 |


### Schematic

![ATOM_LITE_SIMPLE_CIRCUT_20200514](https://user-images.githubusercontent.com/7314973/97381652-e7a2b980-189f-11eb-9598-bc189dea53a2.png)

### Related Link
Datasheet

* [ESP32-PICO](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/datasheet/core/esp32-pico-d4_datasheet_en.pdf)
* [WS2812B-2020](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/datasheet/core/WS2812B-2020_EN.PDF)


### Example

1. Arduino IDE
* To get the code, please click [here](https://github.com/m5stack/M5Atom)
* Before compiling the program, please configure the development board as M5StickC

2. UIFlow
Click [here](https://docs.m5stack.com/#/zh_CN/quick_start/atom/atom_quick_start) to view UIFlow example

[PURCHASE](https://m5stack.com/collections/m5-core/products/atom-lite-esp32-development-kit)