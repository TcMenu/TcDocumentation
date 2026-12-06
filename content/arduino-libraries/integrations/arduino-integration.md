---
title: "Arduino and compatible board integration"
description: "Using the libraries with Arduino cores and platform abstractions."
date: "2021-06-01"
author: "system"
type: "blog"
toc_needed: true
banner: "/products/arduino-libraries/images/front/collage-of-boards.jpg"
---

## Arduino Platform selection

Arduino is the default when no native platform is selected, and nearly all known Genuine and Compatible boards are supported with many tested at every major release. You can review the full range of supported boards [here](${relRef("arduino-libraries.md")})

For Arduino, `PlatformDetermination.h` includes `Arduino.h`, defines `IOA_USE_ARDUINO`, and selects the pin and analog resolution defaults for the board. The Arduino core normally supplies the board macros; **do not define a native SDK build flag in an Arduino build**.

### Specifically for Arduino mbed boards

Arduino mbed cores use the Arduino IO layer and define `IOA_ARDUINO_MBED`; `TMIOA_FORCE_ARDUINO_MBED` can select this path for an otherwise undetected board. The Earle Philhower Pico core is detected separately through `ARDUINO_PICO_REVISION`. 

Do note that native [mbed](${relRef("mbed-integration.md")}) and [PicoSDK](${relRef("picosdk-integration.md")}) builds use different integrations.

## Working with GPIOs

GPIO and analog operations use the Arduino platform implementations. There are methods that make accessing them through IoAbstraction look much like regular Arduino operations. In fact a few macros and inline functions provide 99% compatibility in all cases.

## Working with I2C and SPI

I2C uses `TwoWire*` as `WireType`; `ioaWireBegin()` initializes the default bus. An example I2C bus on Arduino would be `Wire`. It supports read and write operations including write followed by read.

SPI uses `SPIClass*` as `SPIBusType`. Pass the bus and chip-select IO pin to the `SPIHelper`. An example SPI bus on Arduino would be `SPI` or `SPI1`.   The helper also provides bit-banged SPI output.

## Task manager

Call `taskManager.runLoop()` regularly from one thread, normally Arduino's `loop()`. `TaskPlatformDeps.h` selects atomic support for the core: These days most modern boards use `std::atomic` but there are fallbacks for non-lock-free or `std::atmoic` completely missing cases. Events may be submitted from another thread or interrupt; keep the run loop itself single-threaded. See the [library build flags](${relRef("arduino-libraries.md")}) for scheduler and platform options.
