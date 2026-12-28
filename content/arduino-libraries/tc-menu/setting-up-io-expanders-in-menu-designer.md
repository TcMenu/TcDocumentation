+++
title = "Setting up IO-expanders in the menu designer"
description = "How to add, edit, and remove IO expanders in TcMenu Designer, and assign them to input and display plugins during code generation."
tags = "arduino, display-driver, embedded-menu, library"
type = "blog"
date = "2021-08-28"
author =  "dave"
menu = "tc-menu"
banner = "/products/arduino-libraries/images/electronics/arduino/power/io-abstraction-encoder-pcf8574-thumb.jpg"
githublink = "https://github.com/TcMenu/tcMenu"
referenceDocs = "/tcmenu/html/index.html"
weight = 2
toc_needed = true
+++

TcMenu supports adding IO expanders so you can connect inputs or displays using extra I/O pins—such as I2C port expanders (PCF8574, PCF8575, MCP23017, AW9523) or custom expansion hardware—just as easily as regular microcontroller pins. This is built on the [IoAbstraction library](${relRef("io-abstraction.md")}), which wraps both built-in device pins and external expansion hardware behind a common `IoAbstractionRef` interface. Because of this abstraction, code and plugins do not need to care whether a pin is directly on the board or on an external expander chip. In fact, it even makes [swapping out toolchains possible](${relRef("integrations.md")}).

In TcMenu Designer, IO expanders are managed at the project level so that multiple plugins can reference them by name. Any plugin that works with digital pins—for example, rotary encoder and switch input plugins, matrix keyboards, or the LiquidCrystalIO display plugin—can expose an IO expander (`IoAbstractionRef`) property in **Generate Code**. Rather than configuring the expander separately in each plugin, you define your IO expanders once in the project and then select which one each plugin should use.

## Opening the IO Expanders editor

Once you have a project open in TcMenu Designer, click **Io Expanders** in the top navigation bar to open the **Edit IoExpanders** view.

The **Configured IO Expanders** table lists every IO expander available in the project with its **Name**, **Type**, **Details**, and **Actions**:

* **`devicePins` (Internal)** is always present by default and represents the microcontroller's built-in GPIO pins. It cannot be edited or deleted.
* Any custom or I2C expanders you add appear in this table with **Edit** and **Delete** action buttons.

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/io-expander-management-dialog.png" alt="managing IO Expanders in menu designer" /><figcaption>Managing IO Expanders in menu designer</figcaption></figure>

## Adding a new IO Expander

To add an expander, click **Add New** in the **Configured IO Expanders** header to open the **Add IO Expander** dialog:

1. **Expander Name**: Enter a unique name for the expander. The name cannot be empty, cannot duplicate an existing expander name, and cannot be `devicePins` (which is reserved).
2. **Expander Type**: Choose one of the supported expander types:
   * **Custom IO Device**
   * **PCF8574 I2C 8-bit IO**
   * **PCF8575 I2C 16-bit IO**
   * **MCP23017 I2C 16-bit IO**
   * **AW9523 I2C 16-bit IO / LED**
3. Configure the type-specific options (described below) and click **Save** (or **Cancel** to discard).

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/io-expander-adding-editing.png" alt="managing IO Expanders in menu designer" /><figcaption>Adding/Editing IO Expanders in menu designer</figcaption></figure>

### Adding Custom IO Device

Choose **Custom IO Device** when you want to define and initialize the `IoAbstractionRef` yourself in your sketch (for example, for shift registers, SPI expanders, mbed I2C expanders, or custom hardware).

In your sketch, declare a global variable with the **exact same name** as the expander you created in TcMenu Designer. It must be at global scope and must **not** be marked `static`, so that generated code can reference it via `extern`:

    // outside of any function, at global level
    IoAbstractionRef myIoOverI2c = ioFrom8574(0x20, 0);

You would then add a **Custom IO Device** expander named `myIoOverI2c`.

### Adding I2C IO Expanders (PCF8574, PCF8575, MCP23017, AW9523)

When you select **PCF8574 I2C 8-bit IO**, **PCF8575 I2C 16-bit IO**, **MCP23017 I2C 16-bit IO**, or **AW9523 I2C 16-bit IO / LED**, the dialog shows:

* **I2C Address**: The I2C address of the chip (defaults to `32` / `0x20`).
* **Interrupt Pin**: The microcontroller pin connected to the expander's interrupt output, or `-1` if no interrupt pin is used (defaults to `-1`).
* **Inverted** *(PCF8574 and PCF8575 only)*: Check this option if the expander's pin logic should be inverted.

Code generation automatically creates and configures the expander instance for you using the default I2C bus for your board.

**NOTE for mbed:** Continue to define I2C expanders manually in your code using **Custom IO Device**, as the mbed `I2C` instance cannot be inferred automatically.

## Editing an existing IO Expander

To modify an expander, click the **Edit** button in the **Actions** column next to that expander in the **Configured IO Expanders** table. This opens the **Edit IO Expander** dialog, where you can change the **Expander Name** (subject to the same uniqueness and `devicePins` rules), **Expander Type**, and type-specific settings (**I2C Address**, **Interrupt Pin**, and **Inverted**). Click **Save** to apply your changes.

## Removing an IO Expander from the project

To remove an expander, click the **Delete** button in the **Actions** column next to it and confirm the prompt.

**Caution:** Deleting an IO expander removes it from the project. Make sure no plugins in **Generate Code** still reference that expander, or update those plugins to use **Internal** or another expander before generating code. The built-in `devicePins` entry cannot be removed.

## Using an IO Expander in plugins

Once your IO expanders are configured, you can assign them to any plugin that supports an IO expander property:

1. Click **Generate Code** in the top navigation bar.
2. Locate the IO expander property on your input or display plugin (for example, on switch/rotary encoder input plugins or LiquidCrystalIO display plugins).
3. Use the dropdown selector to choose either **Internal** (to use the microcontroller's built-in `devicePins`) or the **Name** of any IO expander you added in **Edit IoExpanders**.

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/io-expander-in-code-generator.png" alt="Choosing IO Expanders in code generator" /><figcaption>Choosing IO Expanders in code generator</figcaption></figure>

Multiple plugins can select the same IO expander—for example, you can share a single PCF8574 or MCP23017 between an LCD display plugin and a switch/encoder input plugin. When you generate code, TcMenu Designer wires each plugin to the selected `IoAbstractionRef` automatically.
