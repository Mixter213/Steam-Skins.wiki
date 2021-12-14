# Description  
My findings and knowledge on the **vgui language**  

# Format  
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