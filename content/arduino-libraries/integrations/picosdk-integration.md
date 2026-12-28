---
title: "PicoSDK integration"
description: "Platform selection and IO integration for native Raspberry Pi Pico SDK builds."
date: "2021-06-01"
author: "system"
type: "blog"
toc_needed: true
banner: "/products/arduino-libraries/images/front/collage-of-boards.jpg"
---

## PicoSDK Platform selection

PicoSDK is the Raspberry Pi provided SDK for native Raspberry Pi Pico builds. It natively uses CMake as the build system.

Define `BUILD_FOR_PICO_CMAKE` consistently for the application and libraries to select native PicoSDK support. 

[Fully worked examples are available for PicoSDK](https://github.com/TcMenu/tcLibraryDev/tree/main/cmakeProject).  

In this case `PlatformDetermination.h` includes `pico/stdlib.h` and uses an 8-bit `pinid_t`. As `PicoSDK` uses pin-numbers itself internally, the mapping is trivial just a thin wrapper around SDK calls. It needs no intermediate mapping objects.

## Working with GPIOs

Pico-specific implementations provide GPIO and analog IO. Given that the SDK uses pin-numbers itself internally, the mapping is trivial just a thin wrapper around SDK calls. It needs no intermediate mapping objects.

The analog device supports both PWM and ADC modes of operation. The PWM and ADC modes use 12 bit values from 0-4095.

## Working with I2C and SPI

I2C uses `PicoI2cWrapper*` as `WireType`; `ioaWireBegin(i2c_inst_t*)` selects the SDK bus. This class supports both read and write operations, including write followed by read.

Hardware SPI uses `spi_inst_t*` as `SPIBusType`. The `SPIHelper` takes an `spi_inst_t*` and a CS pin. This device supports both read and transceive operations. On initialisation it initializes the SPI bus and puts the CS pin into the right state.

## Task manager

Pico task manager support uses a Pico critical section to protect atomic operations across cores. Run `taskManager.runLoop()` regularly from one thread, even when other threads or interrupts submit events. Shared scheduler options are listed in the [library overview](${relRef("arduino-libraries.md")}); see also the [PicoSDK graphics library](${relRef("picosdk-native-cpp-adafruit-gfx.md")}).