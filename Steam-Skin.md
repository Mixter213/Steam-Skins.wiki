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

