---
title: "mbed integration"
description: "Platform selection and IO integration for native mbed builds."
date: "2021-06-01"
author: "system"
type: "blog"
toc_needed: true
banner: "/products/arduino-libraries/images/front/collage-of-boards.jpg"
---

## MBED Platform selection

NOTE: the mbed framework itself is deprecated. We are trying to keep it viable for as long as possible. However, we've recently started to have some difficultly with the toolchain for the boards we have.  

Native mbed is selected by compile flag `__MBED__` bring present when the board is not identified as an Arduino mbed core. `PlatformDetermination.h` defines `IOA_USE_MBED`, includes `mbed.h`, and uses a 32-bit `pinid_t` for mbed pin names. 

**NOTE:** Arduino mbed boards instead use Arduino IO; see the [Arduino guide](${relRef("arduino-integration.md")}) and use `TMIOA_FORCE_ARDUINO_MBED` if you need to force an Arduino mbed board that was not detected.

There are two examples of mbed integration in the shipped with the TaskManager/IoAbstraction/tcMenu library. One demonstrates the use of an `OLED` display with ethernet, the other uses an `LTDC` display frame-buffer.  

## Working with GPIO

The mbed implementations provide GPIO and analog IO. In mbed pins are generally defined using a GPIO class. We have an automatic mapping between each pin and the corresponding GPIO object. The mappings are generated automatically for each pin on first use. 

Because our mbed IO class uses a pin mapping system that requires the pin object to be initialized before it can be used, we need to store each GPIO object against a pin. For this we store them in a `BTreeList`. Unless the list is correctly sized, a one-off memory allocation may occur. Newer boards do not use this system, they instead use an array based index lookup, but there are no functional changes being made on this abstraction.


## I2C and SPI

Mbed I2C uses `I2C*` as `WireType`, with `ioaWireBegin(I2C*)` to select the bus. `extras/SPIHelper.h` selects its mbed hardware SPI abstraction and includes `mbedSpi.h`, which provides `SPIWithSettings` around an mbed `SPI` bus and chip-select pin. Hardware and bit-banged SPI factory objects are owned by the caller.

## Task manager

`TaskPlatformDeps.h` selects the mbed atomic support for native mbed (and Arduino mbed cores). Call `taskManager.runLoop()` regularly from a single thread, normally from the main loop in a native application. The [library overview](${relRef("arduino-libraries.md")}) describes shared build flags and thread-safety considerations.