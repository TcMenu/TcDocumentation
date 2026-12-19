+++
title = "Working with sub-menus - SubMenuItems"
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

Items of type submenu can hold another list of menu items; which are presented as children of this menu item. Depending on the renderer you are using, this will display similar to the main menu when selected. BackMenuItem is silently added during code generation, it is needed to provide the user a way to leave the submenu back to the main menu. It has no configuration and will automatically display as \[Back..\], and when pressed the parent menu will be displayed.

## Class Types for SubMenuItem and BackMenuItem

* Type: `SubMenuItem` and `BackMenuItem` in RuntimeMenuItem.h, default callback type `backSubItemRenderFn`
* Enum returned by `getMenuType()` is MENUTYPE_SUB_VALUE
* [This item is based on RuntimeMenuItem](${relRef("based-on-runtimemenuitem.md")})
* [Information applicable to all menu items](${relRef("menu-item-types.md")})

## Creating a sub menu in the designer

From the add item dialog choose SubMenu item, once created a new entry will be present in the tree. SubMenus are created under the nearest submenu, be that ROOT, or another submenu. In the designer, the BackMenu is not shown but is created automatically during code generation. Be aware that by default menu structures should not exceed 4 levels deep (including Root). See increasing menu depth further down.

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/generatorui-edit-submenu.png" alt="View of sub menu editor in the UI" /><figcaption>SubMenu editor in the UI</figcaption></figure> 

## Accessing SubMenuItem from code

You can get the first child of this submenu as follows, remember from the all menu items page that the other items will accessed via the next property of each item:

    MenuItem* getChild();

## Creating a submenu structure

Using menu builder - [more about menu builder here](${relRef("fluent-menu-builder-intro.md")}):

Notes: Be aware that by default menu structures should not exceed 4 levels deep (including Root). This can be increased, see the `MAX_MENU_DEPTH` and `NAV_ITEM_ARRAY_SIZE` in the main [library and platform setup](${relRef("arduino-libraries.md")}). Once you call `subMenu(..)` on the builder, you're actually putting items into that submenu, and you continue in that submenu until calling `endSub()`.

        TcMenuBuilder& menuBuilder;
        menuBuilder.subMenu(MENU_ID, "ItemName", NoMenuFlags, callbackFunction)
            // items within submenu go here.
            .endSub();

The above will create and populate a submenu, the parameters are:

- `MENU_ID` - The ID of the submenu item.
- `ItemName` - The name of the submenu item.
- `NoMenuFlags` - The menu flags for the submenu item. Either `NoMenuFlags` or `MenuFlags().___`.
- `callbackFunction` - The callback function for the submenu item (rarely used).

## Creating a submenu item from the CLI

Submenu items are slightly different to other items in the EMF file. They must appear BEFORE the first reference to them. To create a submenu item [from the CLI](${relRef("tcmenu-cli-workflow.md")}) here is a template command (options in square brackets are optional):

    tcmenu create-item --parent 0 --type submenu --name SubmenuName [--localonly --readonly --hide]

The structure of a submenu item in the EMF file is as follows, but don't forget it must come before anything that references it:

    {
      "parentId": 0,
      "type": "subMenu",
      "item": {
        "secured": false,
        "name": "SubmenuName",
        "variableName": "SubmenuName",
        "id": 7,
        "eepromAddress": 0,
        "readOnly": false,
        "localOnly": false,
        "visible": true,
        "staticDataInRAM": false
      }
    }
    
