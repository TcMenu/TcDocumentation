---
title: "TcMenu logging for Arduino, PicoSDK, STM32Cube, ESP32-IDF, Zephyr, mbed6"
description: ""
date: "2026-08-10"
author:  "system"
showChildren: true
type: "blog"
githublink: "https://github.com/TcMenu/TcMenuLog"
banner: "/products/arduino-libraries/images/electronics/arduino/taskmgr/taskmanager-conceptual-diagram.png"
---

TcMenu logging provides standardized logging across a wide range of environments.

* Arduino - generally maps to a Serial or similar Print capable device.
* mbed6 - uses the mbed IO facilities to output the logging.
* STM32Cube - uses the standard IO channels so messages are delivered through ST-Link.
* ESP32-IDF - uses the standard IO channels so messages are delivered to the monitor.
* PicoSDK - two choices, either the tty USB channel, or stdio.
* Zephyr West - uses the standard IO channels so messages are delivered to the monitor.

## Getting started

Install [TcMenuLog](https://github.com/TcMenu/TcMenuLog) in your project and enable logging with the build flag `IO_LOGGING_DEBUG=1`. On Arduino, initialise the serial port before logging. For example:

```cpp
#include <IoLogging.h>

void setup() {
    Serial.begin(115200);
    serlogF(SER_WARNING, "Logging started");
}

void loop() {
}
```

## Logging and text utilities

* Consult the [logging guide](${relRef("arduino-logging-with-io-logging.md")}) for logging levels, output destinations and platform-specific initialization.
* Also, this library provides a range of [text utilities for formatting and manipulating strings](${relRef("text-utilities-and-helpers.md")}).
* Full description of the [build flags](${relRef("arduino-libraries.md")}) and configuration options.

