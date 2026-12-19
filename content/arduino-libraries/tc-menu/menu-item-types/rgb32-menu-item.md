+++
title = "Working with RGB color choice items  - Rgb32MenuItem"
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

An item type that represents a color in the Red Green Blue space, optionally also having an Alpha. Colors are represented as values between 0 and 255 for each part and optionally an additional part for Alpha.

## Type information for Rgb32MenuItem

* Type: `Rgb32MenuItem` with default callback of `rgbAlphaItemRenderFn` in `ScrollChoiceMenuItem.h`
* Enum returned by `getMenuType()` is MENUTYPE_COLOR_VALUE
* [This item is based on RuntimeMenuItem](${relRef("based-on-runtimemenuitem.md")})
* [Information applicable to all menu items](${relRef("menu-item-types.md")})
* [RGB color item reference documentation](${refdocs("/tcmenu/html/class_rgb32_menu_item.html")})

## Creating a color menu item using the designer

From the add item dialog choose the RGB Color option. At this point the properties area should look as follows:

<figure><img src="/products/arduino-libraries/images/electronics/arduino/tcMenu/generatorui-edit-rgb.png" alt="image showing the RGB editor" /><figcaption>RGB Item Editor UI</figcaption></figure>

The only RGB specific option is alpha, if this color needs an alpha channel tick the box, otherwise leave un-ticked.

## Working with color items in code

To create an RGB item using menu builder:

    TcMenuBuilder& menuBuilder;
    menuBuilder.rgb32Item(MENU_ID, "ItemName", ROM_SAVE_LOC, alphaInclude, NoMenuFlags, 
            RgbColor32(0, 0, 0), callbackFunction);

The above creates an RGB item and sets the parameters as follows:

- `ITEM_ID`: Unique identifier for the menu item (integer 1..50000)
- `ItemName`: Display name of the menu item
- `ROM_SAVE_LOC`: save location, use `ROM_SAVE` or `DONT_SAVE` with dynamic EEPROM, otherwise a number.
- `alphaInclude`: Include alpha channel in color data
- `NoMenuFlags`: Menu flags, use `NoMenuFlags` for no flags, or `MenuFlags().___` as appropriate
- `RgbColor32`: The default color for the item
- `callbackFunction`: a function to be called back on change

To get and set color data as an `RgbColor32` we can do the following

    RgbColor32 color(255, 255, 255);

    item.setColorData(color); 
    RgbColor32 clr = item.getColorData();
    
On any `RgbColor32` structure you can get a HTML color string such as `#ffffff` for example.

    clr.asHtmlString(buffer, bufferSize, alphaNeeded);

You can check if an menu item is using the alpha channel

    item.isAlphaInUse();

## Creating an RGB menu item from the CLI

To create an RGB menu item [from the CLI](${relRef("tcmenu-cli-workflow.md")}) here is a template command (options in square brackets are optional):

    tcmenu create-item --parent 0 --type rgb --eeprom AUTO --name RgbName [--localonly --readonly --hide]

The structure of an RGB menu item in the EMF file is:

    {
      "parentId": 0,
      "type": "rgbItem",
      "item": {
        "includeAlphaChannel": false,
        "name": "RgbName",
        "variableName": "RgbName",
        "id": 13,
        "eepromAddress": 14,
        "readOnly": false,
        "localOnly": false,
        "visible": true,
        "staticDataInRAM": false
      }
    }

