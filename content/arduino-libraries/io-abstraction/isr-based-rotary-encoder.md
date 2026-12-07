+++
title = "ISR based Rotary encoder resilient to long running tasks"
description = ""
tags = "arduino, digital-io, button-press, switches"
type = "blog"
date = "2026-12-06"
author =  "dave"
menu = "io-abstraction"
githublink = "https://github.com/TcMenu/IoAbstraction"
referenceDocs = "/ioabstraction/html/index.html"
banner = "/images/electronics/arduino/power/io-abstraction-encoder-pcf8574-thumb.jpg"
titleimg = "/images/electronics/arduino/power/io-abstraction-encoder-pcf8574-title.jpg"
weight = 2
+++

In addition to the [standard rotary encoder that does not need interrupt pins](${relRef("switches-rotary-encoder-documentation.md")}), this library also provides an ISR based rotary encoder that is resilient to long-running tasks. This is achieved by registering an interrupt to detect changes in either A or B pins, and recalculate the encoder's position in the interrupt. This means that we need a fast method of GPIO read, and a safe way of applying integer values atomically. 

Unlike the other rotary encoder class, this encoder requires interrupts on both pins. This is because the state machine actually runs within the interrupt handler. As a result of this, there can only be one ISR based rotary encoder.

Both A and B should be wired to the board. Depending on the length of wires you may need external resistors to ensure the signal-to-noise is strong enough to avoid unexpected triggers.

<figure>
<img src="/images/electronics/arduino/tcMenu/wiring-rotary-encoder.png" alt="How to wire encoder"/>
<figcaption>How to wire an encoder with external resistors.</figcaption>
</figure> 

## Supported modes

* Interrupts on both pins: This mode requires interrupts on both pins A and B. It is the most reliable mode, but requires more pins.
* Interrupt for both pins `A | B` on a single interrupt pin. Arrange in hardware for A or B to trigger the interrupt.
* Timer interrupt: This is not heavily tested, but in theory should work.

## How to use `StateMachineEncoder.h`  

Instead of the prior method where we had a helper function to create the encoder, the state-machine encoder uses builder syntax to create the encoder.

We start by initializing switches, and then create  an instance of the builder, normally on the stack. Once the builder is configured (with the GPIO pins and the callback function) we can build the encoder. Lastly, we add the encoder button to the `switches` library so it monitors for button presses.

```
void setupEncoderAndButton() {
    // first initialise switches library (handle buttons and encoders)
    switches.init(asIoRef(internalDigitalDevice()), SWITCHES_POLL_KEYS_ONLY, true);

    // create the encoder and add it to the switches library
    StateRotaryEncoderBuilder builder;
    bool ok = builder.withEncoderPins(pinA, pinB)
        .withPullUpInput(true | false)
        .withListener(&classListener)   // or withCallback(..) function
        .build();

    // Then register with switches for the encoder select button
    switches.onRelease(pinSel, [](pinid_t key, const bool held) { 
        // called when button is pressed down. 
    });

```

You can consult the [IoAbstraction reference documentation](https://www.thecoderscorner.com/ref-docs/ioabstraction/html/_state_machine_encoder_8h.html) for more details on the builder methods.

## Boards that are known to be supported for ISR encoder

* **All AVR boards**, uses inbuilt macros to query the IO registers directly.
* **Nearly all ESP32 and ESP8266** boards are supported for hardware interrupts. Uses direct API calls.
* **SAMD based Arduino** devices are supported and directly query IO registers.
* **Zephyr and mbed based Arduino** devices are supported and use digital read calls.
* **Teensy boards** are supported and use fastDigitalRead.
* **RP2040 Pico boards using EarlePH core** are supported and use direct API calls.
* **PicoSDK, STM32Cube, Zephyr** always map down to interrupt safe API calls

If you have a board that is not supported, you'll see this warning: `Hardware rotary encoder not implemented for this platform`.