# Overview  
This file controls the variables and styles that are applied to all files and elements within steam.  

# Content  
  * I recommend using the "include" property to separate this file into 3 separate segments. I split them into basic.styles , colors.styles , and variables.styles  
    * This can be done by having a file within the styles folder named something.styles and then within have it follow the same format as steam.styles
```  
  banana.styles {

}
```  
    * Then within steam.styles use the include property and target the "banana.styles" file
```  
steam.styles {

	include = "resource/styles/banana.styles"

}