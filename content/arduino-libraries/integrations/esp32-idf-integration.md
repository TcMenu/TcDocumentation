---
title: "ESP32-IDF integration"
description: "Platform selection and IO integration for native ESP32-IDF builds."
date: "2021-06-01"
author: "system"
type: "blog"
toc_needed: true
banner: "/products/arduino-libraries/images/front/collage-of-boards.jpg"
---

## ESP32-IDF Platform selection

Our ESP32-IDF support classes allow a complete menu to be built on an ESP32 device with or without an Arduino component. Use ESP32-IDF 5.5 or greater with CMake.

In order to enable this support, define `BUILD_FOR_ESP32_IDF` as a CMake flag, consistently across the library and application compilation units. This selects the IDF platform rather than Arduino, with an 8-bit `pinid_t`. ESP32 using an Arduino core instead follows the [Arduino integration](${relRef("arduino-integration.md")}).

Given our libraries support both Arduino/ESP32 and ESP32-IDF directly, `PlatformDetermination.h` checks `BUILD_FOR_ESP32_IDF` when deciding if it should include `Arduino.h` and use Arduino functions. In some cases even in Arduino mode, the determination will choose direct ESP32-IDF functions where better options are available.

[Fully worked examples are available for ESP32-IDF](https://github.com/TcMenu/tcLibraryDev/tree/main/cmakeEsp32).

## Working with GPIO

The ESP32 platform implementations provide GPIO mappings for Analog and Digital IO. Just like IoAbstraction, the ESP32-IDF also uses indexed pin-number GPIO identification, so no intermediate mapping is required. 

The abstraction provides a very thin wrapper onto ESP-IDF GPIO and Analog IO functions. All of these functions are implemented using ESP-IDF API functions.

## Working with I2C and SPI

I2C and analog support. I2C uses `Esp32IdfI2CWrapper*` as `WireType`. Both read and write operations are supported, including write followed by read.

Hardware SPI uses `spi_device_handle_t` as `SPIBusType`; pass the configured device and chip-select IO to the SPI helper. It initializes the SPI bus and puts the CS pin into the right state.

## Task manager

`TaskPlatformDeps.h` selects `esp32IdfSupport.h`, which uses the ESP timer for `millis()` and `micros()`, FreeRTOS delays and the shared atomic wrapper. Run `taskManager.runLoop()` regularly from one task only. Configure common library flags as described in the [library overview](${relRef("arduino-libraries.md")}).