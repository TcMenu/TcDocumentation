---
title: "STM32Cube tcMenu framework integration"
description: "Platform selection and IO integration for STM32Cube builds."
date: "2021-06-01"
author: "system"
type: "blog"
toc_needed: true
banner: "/products/arduino-libraries/images/front/collage-of-boards.jpg"
---

## STM32Cube Platform selection

STM32Cube is the native board setup, code generator, toolchain and IDE for STM32 microcontrollers. It provides a range of drivers and middleware for various peripherals and features. We support STM32Cube natively with CMake integration.

Define `BUILD_FOR_STM32CUBE_CMAKE` consistently for the application and libraries to select the native STM32Cube HAL integration. The native platform uses a 32-bit `pinid_t`.

`TaskPlatformDeps.h` selects the STM32Cube support header, which includes `cmsis_os.h` and either the header named by `TCLOG_STM32_HAL_INCLUDE` or a visible `main.h`. The application must provide C-linkage `millis()`, `micros()` and `yield()` functions. The delay implementation uses CMSIS-RTOS `osDelay()`.

[Fully worked examples are available for STM32Cube](https://github.com/TcMenu/stm32-examples).

## Working with GPIOs

The STM32Cube implementations provide GPIO operations based on the HAL. However, the STM HAL is not pin based, it is `PORT + PIN` based. So what we do is to map the pinid_t to the HAL port and pin.

```

void setup() {
    // 1. tell ioAbstraction that PF15 is pin 1
    appendIoaPin(StmGpioDesc(GPIOF, GPIO_PIN_15, 1));


    // 2. then use regular IoAbstraction APIs or use the field in tcMenu!
    internalDigitalDevice().pinMode(1, OUTPUT);
    internalDigitalDevice().digitalWriteS(1, HIGH);
}

```

## Working with I2C and SPI

I2C uses the Cube wrapper in `stmCube/CubeI2cWrapper.h`. `WireType` is defined as `I2C_HandleTypeDef*` which is the HAL mapping class for I2C.

Hardware SPI uses `SPI_HandleTypeDef*` as `SPIBusType`. Pass the configured HAL handle to `ioDeviceForHardwareSpi()` in `extras/SPIHelper.h`: the chip-select IO device must be the main hardware IO abstraction because the HAL handles it. The caller owns the returned object.

## Required function implementations

The platform requires you to have a main.c/h file available, it must export any drivers that are needed by your tcMenu code, for example the SPI bus.

* `uint32_t millis(void);` must be implemented to return milliseconds since the board started. It must be an unsigned 32 bit integer.
* `uint32_t micros(void);` must be implemented to return microseconds since the board started. It must be an unsigned 32 bit integer.
* `void yield(void);` must be implemented to yield the current thread.

## Extras

* `IOA_ENABLE_STM32_HAL_EXTRAS` enables extra HAL based functionality. Currently, enables the BSP NVR EEPROM class. 
* There's also an `LTDC` driver that's shipped in the examples and includes a frame buffer driver.

## Task manager

Run `taskManager.runLoop()` regularly from one thread. Task manager selects the shared atomic wrapper for STM32Cube; events can be submitted from other threads or interrupts. See the [library overview](${relRef("arduino-libraries.md")}) for shared build flags.