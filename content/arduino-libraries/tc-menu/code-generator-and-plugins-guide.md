+++
title = "Code Generator and Plugins guide"
description = "How to use the TcMenu Web Designer code generator, configure plugins and their properties, and understand the generated project files."
tags =  "arduino, display-driver, embedded-menu, library"
type = "blog"
date = "2021-10-20"
author =  "dave"
menu = "tc-menu"
banner = "/products/arduino-libraries/images/front/tcMenu-banner.png"
githublink = "https://github.com/TcMenu/tcMenu"
referenceDocs = "/tcmenu/html/index.html"
weight = 99
toc_needed = true
+++

In this guide we cover code generation in more detail. Once a menu structure has been built in **Menu Edit**, it needs to be turned into code. To do this, click **Generate Code** in the top navigation bar. This opens the **Generate Code** view for your project, similar to the one below.

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/quickstart-menu-designer-codegen.png" alt="Generate Code view within TcMenu Web Designer" /><figcaption>Generate Code view in TcMenu Web Designer</figcaption></figure>

At this point we define the target platform, storage, authentication, input, display, remote connectivity, and theme for the project. Before moving on to plugins and code generation, here are the options at the top of the **Generate Code** page:

* **Application UUID**: Read-only display of the project's unique ID (UUID). If you need to change the project name, description, or UUID, return to **Menu Edit** and edit the root item.
* **Embedded Platform**: Defines the target platform that we are generating for (such as Arduino AVR/Mega2560, Arduino ESP32, STM32Duino, PicoSDK/StmCube CMake, or mbed RTOS). Set this before choosing other options, as it determines which EEPROM, authenticator, and plugin options are available.
* **EEPROM Support**: Shows the selected EEPROM option with a **Change** button to configure how menu state is saved — see [EEPROM configuration documentation](${relRef("menu-eeprom-integrations.md")}).
* **Authenticator Support**: Shows the selected authenticator option with a **Change** button to configure PINs and authentication for remote control — see [Authenticator documentation](${relRef("secure-menuitem-pins-and-remotes.md")}).

## How plugins work

In order to simplify both your code and the designer, inputs, displays, themes and IoT solutions are added using plugins. Plugins are actually defined using a mix of XML and C++ source that's included in the project. Each plugin indicates which boards it can work with, so if a plugin is shown in the selection list, it's likely to work with your hardware.

There are four main plugin sections on the **Generate Code** page: **Choose your Input facilities**, **Select a display plugin**, **Remote capabilities**, and **Choose a theme** (which appears when a graphical display is selected; otherwise it shows **No theme needed**). While you select one Input, one Display, and one Theme plugin, you can add more than one Remote/IoT plugin. Below is an example of a display plugin card in the web designer:

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/generatorui-code-plugin.png" alt="TFT_eSPI plugin within TcMenu Web Designer" /><figcaption>TFT_eSPI plugin within TcMenu Web Designer</figcaption></figure>

On the left side of each plugin card, you'll see the plugin thumbnail with a **Change** overlay—click it to open the plugin picker (which also includes a **Show Deprecated** toggle). Next to the thumbnail are the plugin description, package and author details, license, and a **Click for documentation** link that opens the plugin's documentation in your browser.

### Plugin properties

On the right side of the plugin card, you'll see the editable properties for the plugin—such as pin assignments, display variables, rotation, and buffering options. Each property includes an **Extra Info** button for inline help. There are several types of parameter:

* Header file names and variables, which must follow standard C/C++ naming rules.
* Integer fields, usually bound by a minimum and maximum value.
* Boolean fields, shown as a checkbox.
* Choices in the form of a dropdown where one option must be selected.
* Pin fields that can be `-1`, a positive pin number, or a variable name.
* Font definitions — [see theme documentation on fonts](${relRef("using-custom-fonts-in-menu.md")}).
* IO expander selectors (`Internal` or the name of a configured expander) — [see the IO device documentation](${relRef("setting-up-io-expanders-in-menu-designer.md")}).

### Specific types of plugin

* **Input** (**Choose your Input facilities**): offers choices for menu input such as rotary encoders, touch screens, switches, or joysticks.
* **Display** (**Select a display plugin**): bridges the gap between the menu structure and the display driver.
* **Remote** (**Remote capabilities**): adds remote or IoT control capabilities to your menu.
* **Theme** (**Choose a theme**): for graphical displays, provides the colors, fonts, and spacing.

### Special cases for IoT/Remote plugins

Unlike other plugin types, you can configure more than one remote plugin. Next to the **Remote capabilities** heading is an **Add another** button that adds an extra remote plugin card to the project. Each remote plugin card has a **Remove** button in its top-right corner, or you can choose **No remote capabilities** if you do not need any remote control functionality.

## Generating the Code

At the bottom of the **Generate Code** page, click **Generate Code** to build your project files (you can also click **Save EMF externally** to download the `.emf` menu definition file).

Once code generation completes, the **Code Generation Results** view is displayed with the **Build ID**, **Status**, a **Download Zip** button to download the generated files, a **Dismiss** button to return to the configuration page, and the full generation log (`INFO` and `DEBUG` entries):

<figure>
  <img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/generatorui-code-generator-logging.png" alt="Code Generation Results view in TcMenu Web Designer" />
  <figcaption>Code Generation Results in TcMenu Web Designer</figcaption>
</figure>

### How the code is generated

Code generation starts by turning the menu items into a series of linked lists, one for each submenu. This is fully documented in the [menu item docs](${relRef("menu-item-types.md")}) where the code generated for each specific type is also discussed.

Along with menu structures, a `ConnectorLocalInfo` is created that contains the unique ID (in the form of a UUID) and name of this embedded application. At this point the EEPROM and Authentication are also generated, the next step is to work out what variables, header file includes and setup functions are needed for each plugin. Note that you can also set the board serial number using compiler flags, or even override how it is generated completely for larger scale situations, consult the [build time flags settings](${relRef("arduino-libraries.md")}).

The way this works is that each plugin, Display, then Input, then IoT and lastly theme is asked to generate the includes, variables, and setup functions needed. Menu structures and plugin setup is written into files with the name of the project followed by `_menu.cpp`/`_menu.h`. These two files are overwritten every time code generator runs, so it's best not to edit them.

In addition, some plugins also contain source files, these source files are packaged with the plugin and included into the project during code generation. Most plugin files are not editable, and replaced at every rebuild. Unless the file explicitly says you can edit it, you should not locally edit that file. Exceptions: Theme files are generally not overwritten, if you want to regenerate the theme header file, you'd need to delete the existing one.

In terms of **Project Structure**, the web designer supports placing generated files in several layouts:

* **Plugins in one file, menu structure managed by TcMenu**: All plugin and menu code is generated into `_menu.h` and `_menu.cpp` (the default option).
* **Plugins in one file, menu structure in sketch**: Generates plugin setup in one file while letting you define the menu structure in your sketch (initializer mode).
* **TcMenu files in the current directory**: Separate plugin files alongside the sketch in the project root.
* **TcMenu files in the "generated" directory**: Separate plugin files placed in `generated/`.
* **TcMenu files in the "src" directory** or **Project in "src/" TcMenu files in the "src/generated" directory**: Layouts tailored for PlatformIO and `src/`-based project structures.

Lastly, the INO/main file is checked to ensure that all functions that need to be implemented are present in the sketch. If they are not then code generator will add them. If a list or custom choice item has no rendering function defined there, it will be added.

Example project directory annotated (all-in-one):

     app_icondata.h             user created file not touched by code generator
     ThemeCoolBlueModern.h      theme file, special case, can be edited by user
     esp32Amplifier.emf         EMF file containing the menu definition
     esp32Amplifier_main.cpp    The plugins, menu structures and setup code.
     esp32Amplifier_menu.h      The plugins, menu structures and setup code.
     esp32Amplifier_menu.cpp    The main sketch file, may be INO as well

Example project directory annotated (current directory):

     AmplifierController.h      user created file not touched by code generator
     TestingDialogController.h  user created file not touched by code generator
     additonalCallbacks.cpp     user created file not touched by code generator
     app_icondata.h             user created file not touched by code generator
     EthernetTransport.cpp      file generated by plugin, should be left alone
     EthernetTransport.h        file generated by plugin, should be left alone
     tcMenuTfteSpi.cpp          file generated by plugin, should be left alone
     tcMenuTfteSpi.h            file generated by plugin, should be left alone
     ThemeCoolBlueModern.h      theme file, special case, can be edited by user
     esp32Amplifier.emf         EMF file containing the menu definition
     esp32Amplifier_main.cpp    The menu structures and setup code.
     esp32Amplifier_menu.h      The menu structures and setup code.
     esp32Amplifier_menu.cpp    The main sketch file, may be INO as well 

### The make-up of a typical menu application

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/how-code-is-generated.jpg" alt="Structure of code in menu application" /><figcaption>Structure of code in menu application</figcaption></figure>

In the diagram above, we can see a block diagram view of how an application is formed. On the left is the drawing code, depending on the type of display you use part or all of this structure will be in place. In the middle is the menu manager or `menuMgr` on device. Then over on the right you see the input, user level code, and the remote plugins.

User code and graphical theme code are considered part of your project for you to edit, the rest are mainly generated for you during the code generation run. You can read more about the [drawing code structure](${relRef("rendering-with-themes-icons-grids.md")}) to better understand it.

For any application to work, you need `tcMenu`, `IoAbstraction` and `TaskManagerIO` at a minimum. Depending on the plugins you have chosen, you may need to install additional libraries too. It's best to keep these libraries up-to-date quite frequently. In nearly all cases, they are backward compatible.

### How initializer works

The [menu designer in initializer mode](${relRef("menu-designer-as-initializer.md")}) creates the initial structure for you, and is generally only used with the fluent menu builder, all-in-one and dynamic EEPROM. Instead of editing the menu in designer and then round tripping, you instead just add items yourself in your sketch using the menu builder that's injected there for you. 

### How round tripping works

You can [create your menu project iteratively using round trip](${relRef("menu-designer-round-trip.md")}), going between the designer and your IDE. This is because the Code Generator follows some simple rules.

1. Changes to the INO / main project file are non-destructive. We add new callbacks for you but never remove anything. Code generator also takes a backup before making changes.
2. You can add any additional source or libraries to your project, they will not be affected.
3. The main menu structures and plugin variables and setup code are placed in the `projectName_menu.cpp`/`.h` files; these are overwritten every time around and should not be edited.
4. The plugin source files added to your project again should not be edited, as they are replaced each time around.

## Quick Start display plugins vs manual

For Adafruit and U8G2 there are two types of graphics plugins, quick start and manual (or custom). With quick start plugins, we take all the parameters up front and create all variables needed on your behalf. These are the easiest to get started with if you’re using a compatible display.

For the displays we don’t support with quick start you need to create the graphics variable yourself in the sketch / project file, and then provide that variable in the variable name parameter in code generator. You will also need to provide the variable type name for the graphics library. That is usually the same name as the header file without the .h extension.

When using manual mode you must have initialized the library BEFORE calling setupMenu().

## When there isn't a plugin for the item you need

There will inevitably always be libraries that we do not support, we’ve made the process much easier for [writing your own plugin](${relRef("customise-menu-input-display-plugin.md")}), in most cases very little code will be needed. You could even contribute it back or make your own plugin that others can use!

### The Plugin format

The plugins are not written in Java and they do not need an understanding of Java to work on them. They are purely made up of easily editable XML and C++ source files. They are fully documented in the [Menu designer repo under xmlPlugins](https://github.com/TcMenu/tcMenu/tree/main/xmlPlugins) and we gladly accept PRs that don't break existing functionality!
