# Description  
My findings and knowledge on the **vgui language**  

# Formatting  
  * [Link to useful formatting information](https://developer.valvesoftware.com/wiki/KeyValues)  
## KeyValues  
  Vgui most basic format is a set of values seperated by a whitespace.  
  * `KeyValue KeyValue`  
  
  Vgui can also involve 3 or more sets of values with the use of quotations `""`  
  * `"KeyValue KeyValue" KeyValue`  
  * `KeyValue "KeyValue KeyValue"`  
  * `"KeyValue KeyValue" "KeyValue KeyValue"`  
  
  Vgui can also be separated by an equal sign `=`  
  * `KeyValue = KeyValue`
## Sub-Keyvalues  
  When a Keyvalue has an open curly bracket `{` it becomes a parent keyvalue  
  > A KeyValue is defined recursively as a named key either with a value or children. All keys have names set to them and a search can be performed by the names. If a KeyValue is a parent key, it contains other KeyValues.  
  * Parent Keyvalues require an open and closed curly brackey `{ }`  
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
  * Color codes follow the format of RGBA but must be separated by a whitespace. `20 40 60 255`

# Resource Files  
  Resource files follow a structured format of `file` `control` `colors` `styles` and `layout`  
  * `file` - the first line of the file, it usually has the relative path to the current file  
  * `control` - decides what is rendered on an element  
    * **I do not believe this section does anything in steam skins. **This could be because the control is already set in the main steam files.  
  * `colors` - variables for later use in the file.
    * can use variables declared from the `steam.styles` file
  * `styles` - decides how each element and sub elements look like  
  * `layout` - controls the size, position, and direction of elements and sub elements.  
      ```
      resource/layout/steamrootdialog.layout  {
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
  The control is a section in a resource file that declares what will be modified on an element based on what is programmed in steam. As far as I can tell, you can't add or change this section without modifying something in steam itself and not just within a skin.  
  * Even when I delete the control section. nothing changes / breaks.  
  * most controls contain `ControlName` aswell as those in the below link  
  * [link to control inputs](https://developer.valvesoftware.com/wiki/Understanding_VGUI2_Resource_Files)  

## Colors  
  The Colors section despite its name being **colors** is used for **variables**. the first keyvalue(s) is the variable name, and the second keyvalue(s) are the values
  * This follows the same keyvalue format as above
    ```
      Black = "0 0 0 255"
      ScrollBar.Wide = "19"
    ```
