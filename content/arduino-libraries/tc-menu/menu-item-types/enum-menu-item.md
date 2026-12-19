+++
title = "Working with fixed choices - EnumMenuItems"
description = ""
tags = "arduino, embedded-menu, library"
type = "blog"
date = "2020-11-11"
author =  "dave"
menu = "menu-item-types"
banner = "/products/arduino-libraries/images/electronics/arduino/tcMenu/title-types.jpg"
githublink = "https://github.com/TcMenu/tcMenu"
referenceDocs = "/tcmenu/html/index.html"
toc_needed = true
+++

An item that can represent a known series of values where only one can be selected at a time. Somewhat like a combo box. For enum items these values must be set at compile time, and on AVR / ESP they are in program memory. We store the choice as a zero based integer with the first choice being 0 and so on.

If you want choices that can change at runtime, or acquired from EEPROM or RAM then see [ScrollChoiceMenuItem](${relRef("scrollchoice-menu-item.md")})

## Class types for EnumMenuItem

* Type: `EnumMenuItem` / `EnumMenuInfo` in MenuItems.h
* Type returned by `getMenuType()` is MENUTYPE_ENUM_VALUE
* [This item is based on an Info block](${relRef("based-on-infoblock.md")})
* [Information applicable to all menu items](${relRef("menu-item-types.md")})
* [EnumMenuItem reference documentation](${refdocs("/tcmenu/html/class_enum_menu_item.html")}) 

## Creating an enum item in the designer

From the add item dialog choose Enum item, the editor panel will look similar to:

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/generatorui-edit-enum.png" alt="image showing the enumeration editor" /><figcaption>Enumeration Item Editor UI</figcaption></figure>

To add additional choices, press the Add button below the values list. Click on the enum entry in the list to edit it. Pressing remove deletes the selected item.

## Working with enum menu items in code

To get and set the current values on an enumeration as an integer index.

    uint16_t currentValue = menuItem.getCurrentValue()
    menuItem.setCurrentValue(uint16_t val, bool silent = false)

To get the textual representation of an index:

	void menuItem.copyEnumStrToBuffer(char* buffer, int size, int idx);

Where:

* buffer is where the string will be copied
* size is the size of the buffer
* idx is the index in the enum - for example from calling menuItem.getCurrentValue()

## Creating an enum menu item

Using menu builder - [more about menu builder here](${relRef("fluent-menu-builder-intro.md")}):

    // somewhere globally define the array
    const char* strEnumEntries[] = { "Item 0", "Item 1" };
    constexpr int entrySize = 2;

    // within setup..
    TcMenuBuilder& menuBuilder;
    menuBuilder..enumItem(MENU_ID, "Item Name", ROM_SAVE_LOC, strEnumEntries, entrySize, NoMenuFlags, defVal, callbackFuncton);

The above will create an enum menu item, the parameters are:

- `ITEM_ID`: Unique identifier for the menu item (integer 1..50000)
- `ItemName`: Display name of the menu item
- `ROM_SAVE_LOC`: save location, use `ROM_SAVE` or `DONT_SAVE` with dynamic EEPROM, otherwise a number.
- `decPlaces`: The number of decimal places to format the value to
- `strEnumEntries`: The array of strings to use for the enum entries
- `entrySize`: The number of entries in the enumEntries array
- `NoMenuFlags`: Menu flags, use `NoMenuFlags` for no flags, or `MenuFlags().___` as appropriate
- `defVal`: The default enum selection
- `callbackFunction`: a function to be called back on change


## Creating an enum menu item from the CLI

To create an enum menu item [from the CLI](${relRef("tcmenu-cli-workflow.md")}) here is a template command (options in square brackets are optional):

    tcmenu create-item --parent 0 --type enum --eeprom AUTO --name EnumName [--localonly --readonly --hide]

The structure of a float menu item in the EMF file is as follows, you can add and remove entries from the enumEntries section:

    {
      "parentId": 0,
      "type": "enumItem",
      "item": {
        "enumEntries": [
          "Enum 1",
          "Enum 2"
        ],
        "name": "EnumName",
        "variableName": "EnumName",
        "id": 10,
        "eepromAddress": -1,
        "readOnly": false,
        "localOnly": false,
        "visible": true,
        "staticDataInRAM": false
      }
    }
