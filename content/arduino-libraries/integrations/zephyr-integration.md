---
title: "Zephyr tcMenu framework integration"
description: "Platform selection and IO integration for Zephyr West builds."
date: "2021-06-01"
author: "system"
type: "blog"
toc_needed: true
banner: "/products/arduino-libraries/images/front/collage-of-boards.jpg"
---

## Zephyr Platform selection

Zephyr is an embedded operating system and abstraction around different hardware platforms.

Define `BUILD_FOR_ZEPHYR_WEST` consistently for the application and libraries to select the Zephyr integration. `PlatformDetermination.h` uses a 32-bit `pinid_t` and pulls in the Zephyr platform support. It will link with the needed base libraries.

[Fully worked examples are available for Zephyr](https://github.com/TcMenu/zephyr-examples).

## Working with GPIO

On this platform, there is a disconnect between how GPIO pins are identified. Zephyr uses a device tree with macros to make it available, whereas IoAbstraction uses pin index numbers. Therefore, in order for IoAbstraction to see a Zephyr GPIO, you need to map it to the Zephyr device-tree. 

### Mapping the device tree into pins

To tell IoAbstraction about a particular GPIO, we map it using `appendIoaPin()`. It is up to you if you choose to use IoAbstraction APIs for all interactions or just those that interact with our framework. In summary, if you're only using low-speed GPIO access (rotary encoder, switch etc.), then the performance overhead is minimal. 

Zephyr mapping system works by creating an array of `ZephyrGpioMapping` which holds an IoAbstraction pin-number and also a `gpio_dt_spec`. The pin-number must be smaller than `ZEPHYR_IOA_GPIO_ARR_SIZE` which defaults to 16 but can be defined to a larger value if needed.

```
// 1. globally define the tree mapping
static const gpio_dt_spec dcPin  = GPIO_DT_SPEC_GET(ZEPHYR_USER, disp_dc_gpios);
static const pinid_t dcIoaPin = 5;

void setup() {
    // 2. map dcPin to IoAbstraction pin 5
    appendIoaPin(ZephyrGpioMapping(dcPin, dcIoaPin));

    // 3. then use regular IoAbstraction APIs or use the field in tcMenu!
    internalDigitalDevice().pinMode(dcIoaPin, OUTPUT);
    internalDigitalDevice().digitalWriteS(dcIoaPin, HIGH);
}
```

## Working with I2C and SPI

I2C uses the wrapper declared in `zephyr/ZephyrI2cWrapper.h`, it supports read and write operations on a bus (device pointer) that is already initialized with the right settings. It is a very thin wrapper around the `i2c_*` functions.  It supports read and write operations including write followed by read.

Hardware SPI uses `const struct spi_dt_spec*` as `SPIBusType`, so supply a configured device tree SPI specification and chip-select IO to `SPIHelper` in `extras/SPIHelper.h`. It supports reading and trans-receiving data. It also initializes the SPI bus CS pin to a starting state.

### Handling cases where SPI or I2C are not available

Use compiler define `IO_DISABLE_ZEPHYR_SPI` to turn off SPI if it is not loaded/available, and `IO_DISABLE_ZEPHYR_I2C` to turn off I2C if it is not loaded/available.

## Task manager

`TaskPlatformDeps.h` selects `zephyrSupport.h`, which uses Zephyr uptime and cycle counters for timing, `k_yield()` for yielding, and the shared atomic wrapper. Run `taskManager.runLoop()` regularly from one thread; events may be submitted from other threads or interrupts. Common scheduler and library build flags are listed in the [library overview](${relRef("arduino-libraries.md")}).