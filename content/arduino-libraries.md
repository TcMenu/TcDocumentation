---
title: "Embedded Libraries and Frameworks"
description: "Arduino, PicoSDK, ESP32-IDF, STM32Cube, Zephyr-West, mbed6 Embedded Libraries and Frameworks"
date: "2015-05-04"
author: "system"
showChildren: true
type: "blog"
toc_needed: true
banner: "/products/arduino-libraries/images/front/collage-of-boards.jpg"
---

## Library reference index

Below are the libraries that we have written and actively maintain. You can use these safely in the knowledge that there is both [community](${relRef("community-help.md")}) and [commercial support](${relRef("training-support.md")}) available. They work across a wide range of boards including Arduino, PicoSDK, STM32Cube, ESP32-IDF, Zephyr and mbed6 (fully listed out below).

tcMenu builds on IoAbstraction for input and hardware access, and TaskManagerIO for scheduling and events. These libraries also use TcMenuLog. They can be used separately; LiquidCrystalIO and tcUnicodeHelper provide display and text support where needed.

The guide links are starting points, and the API links lead to generated reference documentation where available. See the [platform table](#what-boards-do-our-libraries-support) and [integration guides](#platform-integration) below for board-specific support and setup.

| Library and purpose | Guide | API reference | Source |
|---|---|---|---|
| tcMenu — menus, designer and remote control | [tcMenu guide](${relRef("tc-menu.md")}) | [API](${refdocs("/tcmenu/html/index.html")}) | [GitHub](https://github.com/TcMenu/tcMenu) |
| IoAbstraction — hardware, input and EEPROM abstractions | [IoAbstraction guide](${relRef("io-abstraction.md")}) | [API](${refdocs("/ioabstraction/html/index.html")}) | [GitHub](https://github.com/TcMenu/IoAbstraction) |
| TaskManagerIO — scheduling, events and atomics | [Scheduling guide](${relRef("task-manager-scheduling-guide.md")}) | [API](${refdocs("/taskmanagerio/html/index.html")}) | [GitHub](https://github.com/TcMenu/TaskManagerIO) |
| TcMenuLog — lightweight logging | [TcMenuLog guide](${relRef("tc-menu-log.md")}) | See guide | [GitHub](https://github.com/TcMenu/TcMenuLog) |
| tcUnicodeHelper — UTF-8 text for displays | [Unicode guide](${relRef("tc-unicode-helper.md")}) | [API](${refdocs("/tc-unicode-helper/html/index.html")}) | [GitHub](https://github.com/TcMenu/tcUnicodeHelper) |
| LiquidCrystalIO — HD44780 displays over device pins or IO expanders | [LiquidCrystalIO guide](${relRef("liquidcrystal-io.md")}) | See guide | [GitHub](https://github.com/TcMenu/LiquidCrystalIO) |

## What boards do our libraries support?

As you can see, tcMenu framework supports a wide range of hardware, including nearly every official Arduino board, most ESP boards, along with PicoSDK, STM32Cube, ESP-IDF, and mbed boards with or without an RTOS. We test our releases on the boards below. 

| Platform                                                     | Processor     | Libraries    | Locking           | DAC | Developer boards we test with   | 
|--------------------------------------------------------------|---------------|--------------|-------------------|-----|---------------------------------|
| [Arduino](${relRef("arduino-integration.md")})               | AVR           | Fully tested | `ATOMIC_BLOCK`    | No  | MEGA 2560, WifiR2               |
| [Arduino](${relRef("arduino-integration.md")})               | SAMD          | Fully tested | `primask/barrier` | Yes | MKR1300                         |
| [Arduino](${relRef("arduino-integration.md")})               | R4 Uno/Nano   | Fully tested | `std::atomic`     | Yes | R4 Uno, R4 Nano                 |
| [Arduino - Seeed](${relRef("arduino-integration.md")})       | SAMD          | Fully tested | `primask/barrier` | Yes | MG126 board                     |
| [Arduino](${relRef("arduino-integration.md")})               | nrf52840      | Fully tested | `std::atomic`     | Yes | Nano 33 BLE devices             |
| [Arduino - Teensy](${relRef("arduino-integration.md")})      | IMXRT1062DVL6 | Fully tested | `std::atomic`     | No  | Teensy 4.0, TFT, encoder        |
| [Arduino - EarlePH](${relRef("arduino-integration.md")})     | RP2040/Pico   | Fully tested | `CriticalSection` | No  | Raspberry PI pico, TFT, encoder |
| [Pico-SDK CMake](${relRef("picosdk-integration.md")})        | RP2040/Pico   | Fully tested | `CriticalSection` | No  | Tested fully within TcLibSDK    |
| [Arduino](${relRef("arduino-integration.md")})               | ESP8266       | Fully tested | `xt_rsil/barrier` | No  | Node MCU, Heltek Wifi 8         |
| [Arduino](${relRef("arduino-integration.md")})               | ESP32         | Fully tested | `std::atomic`     | Yes | Wifi32, AZ Dev Kit              |
| [Arduino](${relRef("arduino-integration.md")})               | ESP32S2       | Fully tested | `Atomic`          | Yes | ESP32S2 Saloma                  |
| [Arduino](${relRef("arduino-integration.md")})               | ESP32S3       | Fully tested | `std::atomic`     | No  | ESP32S3 Tiny                    |
| [Arduino](${relRef("arduino-integration.md")})               | ESP32Cx       | User tested  | `RISCV barrier`   | Yes | ESP32C3 tiny                    |
| [ESP32-IDF 5.5 CMake](${relRef("esp32-idf-integration.md")}) | ESP32Cx       | Fully tested | `std::atomic`     | No  | ESP32Cx OLED and encoder        |
| [ESP32-IDF 5.5 CMake](${relRef("esp32-idf-integration.md")}) | ESP32/ESP32Sx | Fully tested | `std::atomic`     | Yes | ESP32S2 OLED and encoder        |
| [Stm32Duino - Arduino](${relRef("arduino-integration.md")})  | STM32F4       | Fully tested | `std::atomic`     | Yes | Nucleo STM32F4x9ZI OLED         |
| [STM32CubeMX CMake](${relRef("stm32cube-integration.md")})   | STM32F4       | Fully tested | `Atomic`          | Yes | Nucleo STM32F4x9ZI OLED, LTDC   |
| [Zephyr West CMake](${relRef("zephyr-integration.md")})      | STM32F4       | Fully tested | `Atomic`          | Yes | Nucleo STM32F4x9ZI OLED         |
| [mbed 6.0 RTOS](${relRef("mbed-integration.md")})   | STM32F4       | Fully tested | `Atomic`          | Yes | Nucleo STM32F4x9ZI OLED, LTDC   |
| [Arduino - Photon](${relRef("arduino-integration.md")})        | Particle      | User tested  | `primask/barrier` | No  | Unknown, user tested            |  

### CAS and thread safety notes: 

From 5.0 onwards, the default library behavior is to try and use `std::atomic`. If it is available and always lock-free, we then try and use `compare_and_exchange_strong`, reverting to ISR friendly memory barriers for the platform. For unknown boards that fall outside of determination, there is a preprocessor warning that atomic configuration has failed.

Below we explain how the library detects the platform and how it provides thread safety. This is an approximate and simplified pseudocode representation:

 ```
If board is MBED based
   Use mbed CAS operations
Else if board is AVR based
   Use AVR ATOMIC_BLOCK for lock based operations
Else If std::atomic available?
    If integer32 lock free?
        Use std::atomic compare_and_exchange_strong
    Else if PicoSDK detected
        Use PicoSDK critical section
    Else if ARM processor
        Use primask/barrier
    Else if board is ESP based
        Use ESP based memory barrier
    Else if board is RISK-V based
        Use RISK-V based memory barrier
    End If
Else (std::atomic not present)
    If ARM processor
        Use primask/barrier
    Else if board is ESP based
        Use ESP based memory barrier
    Else if board is RISK-V based
        Use RISK-V based memory barrier
    Else
        Warn that interrupts/nointerrupts fallback is used
    End If
End if
 ```

1. Default case `std::atomic` if integer is always lock-free, we are using `std::atomic` `compare_and_exchange_strong`. This provides true CAS and highest performance.
2. ARM `primask/barrier` fallback: if the hardware does not support true CAS (E.G. Cortex-M0), we are emulating at least `compare_and_exchange_strong` with machine instructions to ensure atomicity.
3. Pico `CriticalSection`: on PicoSDK/Arduino Pico EarlePH core we are emulating `compare_and_exchange_strong` locking using a CriticalSection (provided in hardware).
4. ESP8266 `xt_rsil` fallback: on ESP8266 we are emulating `compare_and_exchange_strong` locking using xt_rsil machine instruction.
5. AVR `ATOMIC_BLOCK` on AVR we use the ATOMIC_BLOCK macro to ensure atomicity.
6. `RISCV barrier`: on RISCV we use the RISCV interrupt register and barrier machine instruction to ensure atomicity.
7. The last resort is to fallback to interrupts/nointerrupts. This is not safe and will emit a critical warning.

Additionally, note that on ESP boards we call yield more often within the run loop to prevent watchdog resets.

## Platform integration

The platform guides describe how the libraries select their GPIO, I2C, SPI and task scheduling integrations:

* [Arduino](${relRef("arduino-integration.md")})
* [ESP32-IDF](${relRef("esp32-idf-integration.md")})
* [STM32Cube](${relRef("stm32cube-integration.md")})
* [PicoSDK](${relRef("picosdk-integration.md")})
* [mbed](${relRef("mbed-integration.md")})
* [Zephyr](${relRef("zephyr-integration.md")})

The build flags below apply across the libraries; platform selection flags and platform-specific requirements are described in the guides.

## Developing with PlatformIO and native toolchains

We've got a full range of starter projects for native toolchains and PlatformIO. See the [tcLibraryDev repo for native toolchains and platformio setup](https://github.com/TcMenu/tcLibraryDev) as a starting point. This page also links to starter examples for ESP32-IDF, PicoSDK, Zephyr West, and STM32Cube. 

## Defining Build Flags and Platform settings

Most of our libraries support adding a file locally in the root of your source called `zio_local_definitions.h`, once added this will be included by the platform determination before doing anything else. This allows two ways of setting build level flags, firstly by providing them in the build options, secondly within this file. This means that you can easily define build options when using Arduino 1.x IDE.

### In TcMenuLog

These settings control how logging works, what level of logging is in use, and even how you can override logging completely.

* `IO_LOGGING_DEFAULT_LEVEL` the default logging levels that are on, see the `SerLoggingLevel` enum for possible values that are ORed.
* `IO_LOGGING_DEBUG` turn logging on by defining this.
* `LoggingPort` override the default logging port on Arduino which is `Serial`, on mbed this should be dealt with at runtime.
* `TC_USER_SPECIFIED_LOGGER_INC` indicates that you have created local header file `TcCustomLogger.h` that will define `LoggingPort` that implements the `Print` interface defined either in Arduino or this library.

### In TaskManagerIO

Whenever you include `TaskManagerIO.h` this pulls in `TaskPlatformDeps.h` to work out what platform you're building for, and to create suitable thread safety and CAS or Atomic based locking constructs for that platform. Again the thread safety is so that you can put events into task manager from any thread, or trigger events from interrupts. You should only ever call runLoop from a single thread, usually for the default `taskManager` instance that would be the `loop()` method on Arduino, or `main()` on mbed.

The following build flags can be set either in your build tool or in `zio_local_definitions.h`:

* `DEFAULT_TASK_SIZE` - sets the number of tasks in each block, if you define this flag then you MUST define `DEFAULT_TASK_BLOCKS` too
* `DEFAULT_TASK_BLOCKS` - sets the number of times task manager can allocate a block of size `DEFAULT_TASK_SIZE`
* `TM_ENABLE_CAPTURED_LAMBDAS` redefine task manager callback functions as std::function on boards that support it, therefore allowing argument capture. **WARNING: NOT RECOMMENDED, this may allocate memory at runtime.** 

### In IoAbstraction

Whenever you include `IoAbstraction.h` or include `PlatformDetermination.h` directly, then IoAbstraction needs to work out how to provide all input output features that it supports. This allows the rest of IoAbstraction not to concern itself with platform differences. This goes right down to GPIO, the way I2C works, and even analog IO support. For ESP32 we provide analog input and output using IDF functions, allowing the analog support on ESP32 to support the inbuilt DAC, ADC, and PWM (using LEDC).

Platform related settings:

* `TMIOA_FORCE_ARDUINO_MBED` force Arduino mbed for an undetected mbed board.
* `IOA_DEVELOPMENT_EXPERIMENTAL` only to enable untested features in development.
* `IOA_USE_ESP32_EXTRAS` use ESP32 specific calls instead of the Arduino ones. Can easily be turned on/off, whatever works for your case.
* `IOA_ENABLE_STM32_HAL_EXTRAS` enable STM32 specific HAL features, such as battery backed ROM support.
* `IO_MKR_FORCE_LOWRES_ANALOG` force MKR to use lower 8-bit resolution analog output.
* `STM32_IOA_GPIO_ARR_SIZE` the number of the GPIO that IoAbstraction can map as internal pins, defaults to 16

Switches and encoder settings:

* `SWITCH_POLL_INTERVAL` the poll interval in milliseconds, defaults to 20, changing this alters the other dependent parameters
* `HOLD_THRESHOLD` the number of poll interval ticks before the key is considered held
* `SWITCHES_ACCELERATION_DIVISOR` the divisor to apply to acceleration 0 = extremely fast (untested!), 1 = fast, 2 = regular, 3 = slower
* `REJECT_DIRECTION_CHANGE_THRESHOLD` for hardware rotary encoder debouncing - how long in micros before accepting a direction change.
* `MAX_KEYS` the number of keys to define upfront, the array will be reallocated if needed at runtime.
* `MAX_ROTARY_ENCODERS` the maximum number of rotary encoders that can be used, will not reallocate.
* `MAX_JOYSTICK_ACCEL` the maximum acceleration for analog joystick encoder emulation
* `ALLOWABLE_RANGE` the floating point amount that is used to determine if an analog button press is in range +/-, default is 0.01F
* `TC_LEGACY_ENCODER` if defined the legacy `HardwareRotaryEncoder` class will be used instead of the newer state-based class. 

Touch specific settings:

* `TOUCH_THRESHOLD` the threshold at which a touch is considered to be made, floating point value, default is 0.05F

### In TcUnicode library

Whenever you use TcMenu, TcUnicode is always included as well. It provides UTF-8 unicode support to many display libraries. Here are the configurable options:

* `HUGE_FONT_BITMAPS` switch on 32 bit support for font bitmap ranges, only needed for TcUnicode fonts that are particularly large, as font bitmaps are per unicode block already.

### In TcMenu library

Whenever you include tcMenu.h you include `IoAbstraction`, `SimpleCollections` and `TaskManagerIO` by default. There are a few compile time settings for tcMenu itself, but you can also adjust all the settings for the dependant libraries too. 

Menu item and iteration settings:

* `MAX_MENU_DEPTH` the maximum depth for non-recursive iteration, defaults to 4 levels deep. 
* `NAV_ITEM_ARRAY_SIZE` defines the default stack size for navigation, defaults to 4 levels.
* `NAME_SIZE_T` sets the size of the char field for name items, defaults to 20 chars.
* `UNIT_SIZE_T` sets the size of the char field for analog item units, defaults to 5 chars.
* `TCMENU_NO_DEFAULT_ENCODER` do not allocate a default encoder when there is no other encoder.
* `BUILDER_ALLOCATER_SIZE` used by the builder to determine the block size for info blocks. Defaults to 10 that allows up to 80 items.

Remote connectivity settings:

* `CLIENT_DESC_SIZE` the size of the client information received from a remote device, normally 16.
* `MAX_PIN_LENGTH` the size of the pin storage field, normally 16.
* `HEARTBEAT_INTERVAL` the milliseconds between heartbeat messages
* `MAX_VALUE_LEN` the largest value that can be received in a tag value message, must be at least 40.

Should you need serial number management, (IE you have more than one board):

* `TC_MANUAL_SERIAL_NO_IMPL` indicate that you want to implement `const char * getBoardSerialNumber()` yourself
* `TC_BOARD_SERIAL_NO` string literal containing the board serial number. Defaults to `999999999`

Drawing specific:

* `TC_KEYBOARD_BUTTON_SIZE` for touch screen only. The size of the scroll bar buttons in pixels when there's too many items to fit on the screen.
* `NEED_32BIT_COLOR_T_ALPHA` use 32-bit colour information instead of 16-bit
* `MINIMUM_CURSOR_SIZE` ensure that any cursor on a graphical display is at least this many pixels
* `TC_TOUCH_DEBUG` turn on additional visual diagnotics for touch screens

### In SimpleCollections

Simple collections circular buffer is thread and interrupt safe, this is achieved by checking the board type we have compiled to providing a suitable atomic compare and update facility for that platform. On mbed it uses mbed atomic, on STM32Duino F4 it uses LDREX, on ESP32 it uses the RTOS constructs. On other boards it uses standard Arduino atomic functions. It should be safe on all the boards listed in the supported section, and probably more besides.

* `TMIOA_FORCE_ARDUINO_MBED` force Arduino mbed for an undetected mbed board.
* `SC_USE_ARM_ASM_CAS` **advanced users only**, force the use of ARM LDREX/STREX where we've not carefully tested it.

## Are there differences between platforms

We have tried as hard as we can to avoid any user-level differences in core features between platforms. It should work close to identically on all platforms that we support. There are obviously a few extra features on some platforms that are available to use, but when using these it should be pretty clear they platform specific.
