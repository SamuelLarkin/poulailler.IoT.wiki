# M5Stack

## Links

* [Homepage](https://www.stack.com)
* [M5Stack Community](https://community.m5stack.com)
* [Youtube Channel](https://www.youtube.com/channel/UCozgFVglWYQXbvTmGyS739w)
* [M5Stack Micropython Base Lobo MicroPython](https://github.com/m5stack/M5Stack_MicroPython)

## platformio.ini

```
; PlatformIO Project Configuration File
;
;   Build options: build flags, source filter
;   Upload options: custom upload port, speed and extra flags
;   Library options: dependencies, extra library storages
;   Advanced options: extra scripting
;
; Please visit documentation for the other options and examples
; http://docs.platformio.org/page/projectconf.html

[env:m5stack-core-esp32]
platform = espressif32
board = m5stack-core-esp32
framework = arduino
upload_speed = 921600
targets = upload

; lib_extra_dirs = ~/Documents/Arduino/libraries/
lib_deps = 
  M5Stack
```