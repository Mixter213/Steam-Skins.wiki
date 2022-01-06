# Main Items 

 * These items apply to all or most windows 


## Steam Scheme 

 * steamscheme.res 

 * Can be found in SkinName\resource\steamscheme.res 

 * A lot of this is useless and redundant, but parts are used and are useful for the purpose of theming. 

   * Colors - Useless ( Colors and Variables are handled in steam.styles) 

   * BaseSettings - Useless ( Don't know what this does as its empty ) 

   * LayoutTemplates - Contains Frame, PropertyDIalog, and WizardPanel 

     * Frame - Parts of the Main Window on every window 
       * frame_menu - this should stay 0, not sure what it does but when i click it, breaks 
       * frame_title - Window titlebar ( the part with the name ) 
       * frame_captiongrip - Draggable part of the window 
       * frame_ ( minimize, maximize, close ) - Window Buttons 
       * frame_brGrip - Bottom Right Resizing Box - Area you drag to resize the window 

     * PropertyDialog - Popout Windows - Easiest spot to see is when you are starting a download of a new game
       * sheet - Main window 
       * Buttons ( Apply, Cancel, Ok ) - Different Buttons, ussually at the bottom right of window 

     * WizardPanel - Unknown 

     * Fonts - Useless 

     * Appearances - Might be useless, haven't figured out where these go to 


## Styles 

  * These are where global variables are placed 

  * can be found at SkinName\resource\styles\ 

  * Default files are. . 

    * gameoverlay.styles 

      * I haven't messed with this yet, so to be continued. 


    * steam.styles - Main file where all global files are stored 

      * colors - despite its name, its not used just for colors 

        * colors section stores variables that can be used in other files or later in the same file 

      * styles - section where you can set a name and style following the [Styles Syntax and Format](https://github.com/Mixter213/Steam-Skins/wiki/Steam-VGUI#styles) 

        * the styles section will be used in all files and specific styles will target specific elements 


  * Extra Information 

    * You can use The Include line to link another file to this one 

      * I use this to separate steam.styles into colors.styles and variables.styles for organization 

      * Do not know if the included file needs to be within the same folder or just the resource folder 
 

# Specialized Items

 * These items will include layout files that apply to specific areas 


## Steam Root Dialog 
