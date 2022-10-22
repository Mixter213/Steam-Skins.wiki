# Overview  
  * Here is a list of known Items that belong to this file.  
  * If you see something missing or want to know more about x, feel free to post in the issues tab.  

# Styles  
  * **CSteamRootDialog** - Style for the main Container.  
  * Frame  
    * **FrameTitle** - Title bar at the top of Container.  
      * :framefocus  
    * **Buttons** - Buttons that controls the Steam Application.  
      * **FrameRestoreButton** - Restore Button.  
      * **FrameMinimizeButton** - Minimize Button.  
      * **FrameMaximizeButton** - Maximize Button.  
      * **FrameCloseButton** - Close Button.  
      * :hover :disabled :active :framefocus :framefocus:hover  
  * **ClientTitle** - Title bar at the top of Container (but more specific than FrameTitle)  
    * :FrameFocus  
  * **Menu** - Menu Container at the top left of screen  
    * More control can be found in menus > steam.menu  
    * More styling can be found in basic.styles (steam.styles if you're using Steam's Default file)  
  * Top Bar  
    * UniverseLabel  
    * VRButtonExit  
    * Inbox  
      * inbox_button  
        * :disabled :hover :selected  
      * inbox_button_active
        * :disabled :hover :selected  
    * Inbox Dropdown List  
      * inboxmenuitem  
      * inboxmenuitem_active  
        * :hover  
    * announcement_button  
      * :hover  
      * announcement_button_active  
    * parental_lock_button  
      * :hover :selected :selected:hover
    * support_alert
      * :hover
    * support_alert_ack
      * :hover
    * CFriendPanel
    * AddGameButton
      * :hover

* Colors
  * Based on Steam's Default file
  * support_flag_red = "169 72 71 255"  
  * support_hover_red1 = "193 94 93 255"  
  * support_hover_red2 = "156 64 63 255"  
  * inbox_active_text = "text"  
  * inbox_inactive_text = "labeldisabled"  
  * backdrop = "20 20 20 255"  
  * disabledborder = "63 63 63 255"

* Layout
  * frame_captiongrip  
    * Container to drag around the Steam Application.
  * UINavigatorPanel  
    * Container for the Web Panel and Navigation Buttons
  * UIStatusPanel  
    * Container for the Downloading Status.
  * MenuBar  
    * Container for the Menu Buttons at the top left of the screen.
  * frame_minimize,frame_maximize,frame_close
    * Top Right buttons that controls the Steam application
      * Top Left if you're a Mac user
  * fullscreen
    * Big Picture Button
  * startvr, exitvr
    * VR Buttons
  * AccountButton
    * Account Button Container (Dropdown will be below this)
  * InboxButton
    * Inbox Button Container (Dropdown will be below this)
  * AnnouncementButton
  * ParentalLockButton
  * universe_label, EOLAlert, SupportAlert
  * add_game
  * view_friends