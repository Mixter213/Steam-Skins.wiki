# Description  
  My findings and knowledge on the **VGUI Language**  

# Formatting  
  * [Link to useful formatting information](https://developer.valvesoftware.com/wiki/KeyValues)  

## KeyValues
  VGUI most basic format is a set of values separated by a whitespace.
  * `KeyValue KeyValue`  

  VGUI can also involve 3 or more sets of values with the use of quotations `""`  
    * `"KeyValue KeyValue" KeyValue`  
    * `KeyValue "KeyValue KeyValue"`  
    * `"KeyValue KeyValue" "KeyValue KeyValue"`  

  VGUI can also be separated by an equal sign `=`  
    * `KeyValue = KeyValue`  

## Sub-KeyValues  
  When a KeyValue has an open curly bracket `{` it becomes a parent KeyValue.  
  > A KeyValue is defined recursively as a named key either with a value or children. All keys have names set to them and a search can be performed by the names. If a KeyValue is a parent key, it contains other KeyValues.  
  * Parent KeyValues require an open and closed curly bracket `{ }`  
  * The brackets can be placed on the same line or separated out onto a new line  
```  
  KeyValue {}  
```  

```  
  KeyValue {  

  }  
```  

```  
  KeyValue  
  {  

  }  
```  

## Color Codes  
  * Color codes follow the format of RGBA but must be separated by a whitespace `20 40 60 255`  

# Resource Files  
  * [Link to Res file format values](https://developer.valvesoftware.com/wiki/Steamscheme.res_file_structure)  
  * [link to control inputs](https://developer.valvesoftware.com/wiki/Understanding_VGUI2_Resource_Files)  
  * [link to Styles and Layout values](https://developer.valvesoftware.com/wiki/VGUI_Editing)  

  Resource files follow a structured format of `file` `control` `colors` `styles` and `layout`  
  * `file` - the first line of the file, it usually has the relative path to the current file.  
  * `control` - determines what is rendered on an element  
    * **I do not believe tihs section does anything in steam skins. This could be because the control is pre set in the main steam files.**  
  * `colors` - variables for later use in the file.  
    * You can use variables declared from the `steam.styles` file.  
  * `styles` - determines how each element and sub elements look like.  
  * `layout` - controls the size, position, and alignment of elements and sub elements.  
```  
resource/layout/steamrootdialog.layout {  
  control {  

  }  

  colors {  

  }  

  styles {  

  }  

  layout {  

  }  

}  
```  

## Control  
  The control is a section in a resource file that declares what will be modified on an element based on what is programmed in steam. As far as I can tell, you can't add or change this section without modifying something in steam itself and not just within a steam skin.  
  * Even when I delete the control section. nothing changes / breaks.  
  * Most controls contain `ControlName` aswell as those in the below link  

## Colors  
  The Colors section despite its name being **colors** is used for **variables**. the first keyvalue(s) is the variable name, and the second keyvalue(s) are the values  
  * [Basic variable values](https://developer.valvesoftware.com/wiki/Steamscheme.res_file_structure)  
  * [Basic Colors Overview](https://developer.valvesoftware.com/wiki/VGUI_Editing#Colors)  
    * Note all of them might not be used in a skin  
  * This follows the same keyvalue format as above  
```  
  Black = "0 0 0 255"  
  ScrollBar.Wide = "19"  
```  

## Styles  
  The styles section contains everything visual with an element.  
  * [link to Styles values](https://developer.valvesoftware.com/wiki/VGUI_Editing)  
```  
  "KeyValue" {  
    bgcolor = "black"  
  }  

  "KeyValue KeyValue" {  
    bgcolor = "0 0 0 255"  
  }  
```  
  * Render & Render_BG determines how an item will be colored / rendered.  
    * [Old Format](https://developer.valvesoftware.com/wiki/Steamscheme.res_file_structure#Draw_Procedures)  
    * [New Format](https://developer.valvesoftware.com/wiki/VGUI_Editing#Render_commands)  
    * render - the image / color is rendered in front of the container.  
    * render_bg - the image / color is rendered behind the container.  
```  
  render {  
    0 = "fill( x0, y0, x1, y1)"  
  }  

  render_bg {  
    0 = "fill( x0, y0, x1, y1)"  
  }  

  Property {  
    integer = style( start_left, start_top, end_right, end_bottom, Color/Image)  
  }  
```  
  * Integer - This number is mostly ignored, but is needed to work.  
    * Can be any integer in any order.  
    * Steam will read top to bottom.  
  * You can add and subtract **From** each position like so `start_left - 10` or `end_bottom + 10`
  * Positioning
    * x0 = Marks the **Left** of the container  
    * x1 = Marks the **Right** of the container  
    * y0 = Marks the **Top** of the container  
    * y1 = Marks the **Bottom** of the container  
  * Style  
    * fill
      * Fills an area with a single color. Takes an extra color parameter, which needs to defined earlier in the "Colors" section of the styles file.
    * image
      * Draws an image at the area, with no scaling. Takes the file name of the image as it's last parameter.
    * image_tiled
      * Draws the image as often as possible in the specified area. Useful for variable areas.
    * image_scale
      * Draws an image at the area, scaling it to fit the specified area. Takes the file name of the image as it's last parameter.
    * image_proportional
      * Draws an image at the area, scaling proportionally to fit the specified area. Takes the file name of the image as it's last parameter.
    * gradient
      * Fills an area with color gradient, top to bottom. Takes two colors, the color to draw at the top and the color to draw at the bottom.
    * gradient_horizontal
      * Draws a horizontal gradient.
    * dashedrect
      * Draws a dashed rectangle with the specified color.

## Layout  
  The Layout section contains the position, size, and alignment of the elements.  
  * [Basic Layout Overview](https://developer.valvesoftware.com/wiki/VGUI_Editing#Layout_files)  
  * All layout items either start with `place` or `region`  
    * `Region` - > Describes a region in which to do layout, that can be referenced by Place commands  
    * `place` - > Layouts a list of controls vertically or horizontally  
  * Default Items tend to be Top -> Bottom , Left -> Right, so elements will always start at the Top Left in the direction of Down Right.  
  * Some values you might think work, don't. and some you wouldn't think would, does. so trial and error different things and see what works.  
