+++
title = "Working with action items - ActionMenuItems"
description = ""
tags = "arduino, embedded-menu, library"
type = "blog"
date = "2020-11-15"
author =  "dave"
menu = "menu-item-types"
banner = "/products/arduino-libraries/images/electronics/arduino/tcMenu/title-types.jpg"
githublink = "https://github.com/TcMenu/tcMenu"
referenceDocs = "/tcmenu/html/index.html"
toc_needed = true
+++

Action menu items represent a menu item that does nothing more than run the callback when it is selected. There is no hard requirement for it to have a callback, but one without a callback would have no purpose.
 
## Type information for ActionMenuItem

* Class type: `ActionMenuItem` / `AnyMenuInfo` in MenuItems.h
* Enum returned by `getMenuType()` is MENUTYPE_ACTION_VALUE
* [This item is based on an Info block](${relRef("based-on-infoblock.md")})
* [Information applicable to all menu items](${relRef("menu-item-types.md")})
* [ActionMenuItem reference documentation](${refdocs("/tcmenu/html/class_action_menu_item.html")}) 

## Creating an object from the designer

Choose to add a new menu item, and from the dialog choose Float item, once created the properties panel will look similar to:

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/generatorui-edit-action.png" alt="image showing the action editor" /><figcaption>Action Editor UI</figcaption></figure>

For action items there are no special fields over and above the ones for all menu items.

## Accessing action menu items from code

There are no specific functions for action items.

## Creating an action item 

Using menu builder - [more about menu builder here](${relRef("fluent-menu-builder-intro.md")}):

    TcMenuBuilder& menuBuilder;
    menuBuilder.actionItem(MENU_ID, "Add", NoMenuFlags, callbackFunction);

The above will create an action menu item, the parameters are:

* `MENU_ID`: The unique ID for the menu item.
* `ItemName`: The name of the menu item.
* `NoMenuFlags`: Menu flags, use `NoMenuFlags` for no flags, or `MenuFlags().___` as appropriate.
* `callbackFunction`: Either a callback function or nullptr.

## Creating an action menu item from the CLI

To create an action menu item [from the CLI](${relRef("tcmenu-cli-workflow.md")}) here is a template command (options in square brackets are optional):

    tcmenu create-item --parent 0 --type action --name ActionName [--localonly --readonly --hide]

The structure of an action menu item in the EMF file is:

    {
      "parentId": 0,
      "type": "actionMenu",
      "item": {
        "name": "ActionName",
        "variableName": "ActionName",
        "id": 3,
        "eepromAddress": 0,
        "readOnly": true,
        "localOnly": true,
        "visible": false,
        "staticDataInRAM": false
      }
    }

