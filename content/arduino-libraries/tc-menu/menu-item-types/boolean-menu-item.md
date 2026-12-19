+++
title = "Working with boolean values - BooleanMenuItems"
description = ""
tags = "arduino, embedded-menu, library"
type = "blog"
date = "2020-11-11"
author =  "dave"
menu = "menu-item-types"
githublink = "https://github.com/TcMenu/tcMenu"
referenceDocs = "/tcmenu/html/index.html"
toc_needed = true
+++

An item that can represent only boolean true or false. It can be configured to show as ON/OFF, TRUE/FALSE or YES/NO as required.

## Type information for BooleanMenuItem

* Class Type: `BooleanMenuItem` / `BooleanMenuInfo` in MenuItems.h
* Enum returned by `getMenuType()` is MENUTYPE_BOOLEAN_VALUE
* [This item is based on an Info block](${relRef("based-on-infoblock.md")})
* [Information applicable to all menu items](${relRef("menu-item-types.md")})
* [BooleanMenuItem reference documentation](${refdocs("/tcmenu/html/class_boolean_menu_item.html")}) 

## Creating an object from the designer

Choose to add a new menu item, and from the dialog choose Boolean item, once created the properties panel will look similar to:

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/generatorui-edit-boolean.png" alt="image showing boolean item editor UI" /><figcaption>Boolean Item Editor UI</figcaption></figure>

Here we will only look at the boolean specific fields, see here for [common properties for all menu items](${relRef("menu-item-types.md")})

Naming - the names to use for true and false.

* YES / NO - presents as textual values 
* TRUE / FALSE - presents as textual values
* ON / OFF - presents as textual values 
* CHECKBOX - presents as a checkbox

## Accessing boolean menu items from code

You can get and set a boolean menu items value by calling:

    bool b = menuItem.getBoolean();
    menuItem.setBoolean(b);

You can check which type of naming (on/off, yes/no etc) it should use by calling:

    BooleanNaming naming = menuItem.getBooleanNaming();

## Creating a boolean menu item

Using menu builder - [more about menu builder here](${relRef("fluent-menu-builder-intro.md")}):

        TcMenuBuilder& menuBuilder;
        menuBuilder.boolItem(MENU_ID, "ItemName", ROM_SAVE_LOC, NAMING_YES_NO, NoMenuFlags, defVal, callbackFunction);

The above will create a boolean menu item, the parameters are:

- `ITEM_ID`: Unique identifier for the menu item (integer 1..50000)
- `ItemName`: Display name of the menu item
- `ROM_SAVE_LOC`: save location, use `ROM_SAVE` or `DONT_SAVE` with dynamic EEPROM, otherwise a number.
- `NoMenuFlags`: Menu flags, use `NoMenuFlags` for no flags, or `MenuFlags().___` as appropriate
- `defVal`: The default value of the menu item
- `callbackFunction`: a function to be called back on change 


## Creating a boolean menu item from the CLI

To create an boolean menu item [from the CLI](${relRef("tcmenu-cli-workflow.md")}) here is a template command (options in square brackets are optional):

    tcmenu create-item --parent 0 --type boolean --eeprom AUTO --name BoolName [--localonly --readonly --hide]

The structure of a boolean menu item in the EMF file is:

    {
      "parentId": 0,
      "type": "boolItem",
      "item": {
        "naming": "TRUE_FALSE",
        "name": "BoolName",
        "variableName": "BoolName",
        "id": 4,
        "eepromAddress": 4,
        "readOnly": false,
        "localOnly": false,
        "visible": true,
        "staticDataInRAM": false
      }
    }

naming can be: TRUE_FALSE, YES_NO, ON_OFF, CHECKBOX
