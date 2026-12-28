# Changelog

## <a href="https://github.com/toneiv/UbikiTouch/milestone/66?closed=1">1.23.0</a> - 28/12/2026
<!-- whats-new -->
- New Actions: **Custom Root actions**, **Custom Shizuku actions** - ability to define your own actions using either Shizuku or Root (see **Actions** / **My actions**)
- New Action: **Media sound on/off** - mutes or unmutes the sound of videos and music (see **Actions** / **Settings** / **Toggle**)
- New setting: **Fling sensitivity** - adjusts how easily the tracker is flung away (see the cursor **Fling** settings)
- New design of the **Menu actions** and **Trigger actions** settings: the actions and their angles are displayed around the trigger on a drawing of a phone
- New design of the recording of **Custom actions**: the actions found are outlined on the screen, touch actions are recorded with simple **Cancel** and **Save** buttons
- Fixed: slow clicks and double clicks on the trigger were ignored when a **Double click** action was set
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/65?closed=1">1.22.0</a> - 14/12/2026
<!-- whats-new -->
- New Action: **Favorite Apps** - set your favorite apps to be displayed in a grid (see **Actions** / **System** / **Navigation**)
- Various bug fixes and improvements

## 1.21.1 - 11/12/2026

- Various bug fixes and improvements
  
## 1.21.0 - 09/12/2026
<!-- whats-new -->
- Graphic redesign
- Various bug fixes and improvements

## 1.20.1 - 03/12/2026

- Added the missing translations for **Broadcast actions**
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/64?closed=1">1.20.0</a> - 01/12/2026

- New Actions: **Broadcast actions** - broadcast your own intents to control other apps or trigger external tools (see **Actions** / **Broadcast actions**)
- New option: the first and last handles of the slider can now be moved to leave an area without any action at the beginning and / or at the end of the menu (see **Menu actions**)
- New Actions: **Screen rotation 0°**, **Screen rotation 90°**, **Screen rotation 180°**, **Screen rotation 270°** (see **Actions** / **Actions**)
- New option: **Show/hide navigation bar** - this feature is available subject to the necessary permissions and on certain devices only (see **Misc** / **Gestures and navigation bar**)
- New option: **Disable system back gesture** - this feature is available subject to the necessary permissions and on certain devices only (see **Misc** / **Gestures and navigation bar**)
- Various bug fixes and improvements

## 1.19.0 - 23/11/2026

- Improvements in **Custom Actions** : the custom action editor now displays actions as a decision tree
- New Option: **Activate on lock screen** - make UbikiTouch available on the lock screen (see **Misc** / **Lock screen**)
- Various bug fixes and improvements

## 1.18.0 - 17/11/2026

- New Option: **Exponential cursor movement** - modulation of the cursor's acceleration based on the tracker's acceleration (see **Auto Cursor** / **Behaviour**)
- Improved smoothness and responsiveness of the swipe menus (pie, curve and wave) and of the tracker and cursor : lighter rendering, a more fluid cursor trail and continuous spring animations
- Various bug fixes and improvements

## 1.17.18 - 15/11/2026

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/63?closed=1">1.17.17</a> - 13/11/2026

- Shortcuts and custom icons no longer revert to the default icon after a reboot or after some time on devices that automatically clear app caches (Xiaomi/POCO with HyperOS/MIUI, cleaner apps...)
- Improvements in App shortcuts: more apps can now be used as shortcut actions, apps whose shortcut screen cannot work from the app are detected and disabled in the list
- App icons and icons picked from the icon pack are now sharp on high-density screens

## 1.17.16 - 09/11/2026

- Introduction of an optional programme to support developer: if the app makes your daily life easier, a tip lets me spend more time on it: new features arrive sooner and bugs get fixed faster (see **Misc/Tips scheme**)

## 1.17.15 - 04/11/2026

- Bug fixes: Some intents related to custom actions were no longer working properly

## 1.17.14 - 03/11/2026

- Bug fixes: under certain conditions and on certain devices, the user interface was not reactivated correctly when the screen was turned on

## <a href="https://github.com/toneiv/UbikiTouch/milestone/62?closed=1">1.17.13</a> - 02/11/2026
- Bug fixes: changes made to the way intent triggers are managed had broken the previous approach

## 1.17.12 - 27/10/2026

- New Action: **Temporarily disable triggers for Xms** (long click to modify the delay)
- New Actions: **Move the cursor to the beginning** and **Move the cursor to the end**
- New Option: ability to set the minimum duration for a long press on triggers up to 70 ms
- New Option: ability to add shortcuts to launcher from **Misc**
- New Shortcuts: enable/disable triggers left/right/bottom
- Added an option to enable/disable Shizuku Actions - see **Required permission**
- Shizuku can now be used in place of the Root or Write Secure Settings permission for all relevant actions
- Improved handling of the user on/off switch to enable/disable the service
- Improvements to Backup and Restore Management
- Improvements in calibration wizard

## <a href="https://github.com/toneiv/UbikiTouch/milestone/61?closed=1">1.17.11</a> - 06/10/2026

- Added an option to set a time limit for the **Screenshot** action – see **Actions/Screenshot** (long press)
- Bug fixes: root gestures would freeze and become unresponsive after a certain amount of time
- Bug fixes: shortcuts were not always executed correctly
- Bug fixes: activities were not always executed correctly when using recent or previous apps
- Bug fixes: unnecessary **Google Play unavailable** notification
- Bug fixes: some default custom actions (per-app or general) were not being executed
- Improved performance and reliability

## <a href="https://github.com/toneiv/UbikiTouch/milestone/60?closed=1">1.17.10</a> - 24/09/2026
- Improved synchronisation between the brightness slider and the system brightness slider
- New option to fine-tune the synchronisation settings between the brightness slider and the system slider (see Volume and brightness sliders)
- Fixed a bug affecting the long-press action on the trigger

## <a href="https://github.com/toneiv/UbikiTouch/milestone/59?closed=1">1.17.9</a> - 07/09/2026
- Improvements to the management of the Root service
- New languages: Turkish, Vietnamese

## <a href="https://github.com/toneiv/UbikiTouch/milestone/58?closed=1">1.17.8</a> - 12/08/2026
- New option : disable or enable the triggers when the notifications pane is open (see **Misc**)
- Fixed a bug that prevented the multimedia volume slider from functioning correctly under HyperOS
- Fixed a bug affecting the use of the "Show cursor left/right" shortcuts
- Improved detection of clicks, long clicks, double clicks on triggers

## 1.17.7 - 31/07/2026

- New options : define the **single-click**, **long-click** and **double-click** actions for the list of recent apps
- New options for Shizuku and Root in recent apps : force stop, force stop and remove from recents, force stop and restart
- New option in recent apps : show information screen
- New option : button to restore the default colour in the colour palettes
- Fixed : under certain circumstances, the screen might stop responding when using the volume or brightness slider
- Update target API

## <a href="https://github.com/toneiv/UbikiTouch/milestone/57?closed=1">1.17.6</a> - 27/07/2026

- New option : display the current slider value (see **Volume and brightness sliders**)
- New option : define slider background color and transparency (see **Volume and brightness sliders**)
- New option : hide/show auto brightness button (see **Volume and brightness sliders**)
- New option : choose position of auto brightness button (see **Volume and brightness sliders**)
- New option : hide/show volume type selection button (see **Volume and brightness sliders**)
- New option : choose position of volume type selection button (see **Volume and brightness sliders**)
- Fixed: changing the default colors for the volume and brightness slider

## 1.17.5 - 23/07/2026

- Various bug fixes and improvements

## 1.17.4 - 22/07/2026

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/56?closed=1">1.17.3</a> - 22/07/2026

- New option : define slider background color and transparency (see **Volume and brightness sliders**)

## 1.17.2 - 21/07/2026

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/55?closed=1">1.17.1</a> - 20/07/2026

- New design of the sliders and possibility to choose orientation (see **Volume and brightness sliders**)
- New option : display the app that has focus in the list of recent apps (see **Recent Apps**)
- Fixed: the toggle tile was not available on some systems
- Fixed: the blacklist was not working properly with certain applications
- Fixed: incorrect display of the tutorial screen
- Memory footprint and performance improvements

## 1.17.0 - 03/07/2026

- New option : display the app that has focus in the list of recent apps (see **Recent Apps**)
- Fixed: the toggle tile was not available on some systems
- Memory footprint and performance improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/54?closed=1">1.16.13</a> - 12/06/2026

- Fix: Shizuku actions were not working properly on specific versions of Android

## 1.16.12 - 09/06/2026

- Various bug fixes and improvements

## 1.16.11 - 01/06/2026

- New Action: **Previous app** (Shizuku required)
- New Action: **Recent apps** (Shizuku required)
- New Action: **Kill current app** (Shizuku required)
- New Action: **Remove current app from recent apps** (Shizuku required)
- New Action: **Remove all apps from recent apps** (Shizuku required)
- Fix : In-app purchases were unavailable on certain versions of Android

## 1.16.10 - 25/04/2026

- Fix : unexpected crash in Android 6

## 1.16.9 - 23/04/2026

- Fix : improved vibration support for recent versions of Android

## 1.16.8 - 21/04/2026

- Fix : improved vibration support for recent versions of Android

## 1.16.7 - 15/04/2026

- New option : tracker fling effect (see **Auto Cursor / Behaviour**)
- New traduction : Japanese
- Fix : improvements to the management of recent applications (classic version and root version)

## 1.16.6 - 14/04/2026
- Fix : bug in recent apps

## <a href="https://github.com/toneiv/UbikiTouch/milestone/53?closed=1">1.16.5</a> - 13/04/2026

- New Action: **Previous app** (root required)
- New Action: **Recent apps** (root required)
- New Action: **Kill current app** (root required)
- New Action: **Remove current app from recent apps** (root required)
- New Action: **Remove all apps from recent apps** (root required)
- Fix : some custom icons were displayed incorrectly
- Fix : restoring preferences from a backup file could fail in certain circumstances

## <a href="https://github.com/toneiv/UbikiTouch/milestone/52?closed=1">1.16.4</a> - 23/03/2026

- Fixed a bug that prevented a custom action from being executed via a widget under certain conditions
- Fixed a bug that prevented PIP from triggering when using the Home action
- Fixed a bug that prevented the multimedia volume slider from functioning correctly under HyperOS
- Improvement of the triggering function of secondary actions based on distance
- Added the ability to select the system launcher in the blacklist
- Fixed a bug that prevented the shortcut actions icon from being updated
- Fixed a bug that incorrectly triggered the long click action of the trigger for a trigger-only menu
- Improved implementation of shortcuts to WhatsApp calls or conversations
- Extended sensitivity area on the audio and brightness slider
- Change the behaviour of clicking outside the audio and brightness slider to close it so that it does not interact with the application underneath
- Removal of tiles that are not compatible with the current device version
- Improved root rights management
- Better handling of optional rights requests when an action attempts to use a missing permission
- Revocation of permission "Block physical buttons"
- Various bug fixes and improvements

## 1.16.3 - 15/10/2025

- New option : sound on/vibrate (see **Toggle actions**)
- Fixed a bug preventing Shizuku from being handled correctly

## 1.16.2 - 28/07/2025

- Update target API
- Fixed a bug in vibration management
- Fixed a bug in the display of selected shortcuts for actions on menus or triggers

## 1.16.1 - 05/07/2025

- Various bug fixes and improvements

## 1.16.0 - 02/07/2025

- Graphical refresh of the interface

## 1.15.2 - 14/04/2025

- Fix : Incorrect cursor colours with circle shape

## 1.15.1 - 07/04/2025

- Fix : Incorrect cursor colours with autoclick activated

## 1.15.0 - 31/03/2025

- Possibility of customising the icon for **Shortcut** actions
- Possibility of adjusting color and transparency of the ring and dot part of the cursor
- Bluetooth toggle action removed for Android versions above 13
- Fix : Pie menu angles not duplicated using the duplicate actions function
- Fix : Apparition of permanent cursor on screen when editing settings
- Alphabetical sorting of application shortcuts
- Minimum trigger height set at 5%
- Maximum trigger width set at 200px
- Various bug fixes and improvements

## 1.14.2 - 09/09/2024

- Various bug fixes and improvements

## 1.14.1 - 07/09/2024

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/50?closed=1">1.14.0</a> - 06/09/2024

- Possibility of defining up to 5 actions and 5 sub-actions per menu instead of 4 previously (Pro version)
- New "Trigger only" menu to use trigger actions only (Pro version)
- New option : double click for trigger action (see **Trigger actions**) (Pro version)
- New option for revealing the trigger area in a colour of your choice when it is touched. This can be useful for triggering clicks and long clicks on the trigger area (see **Trigger actions**)
- Shizuku support for granting Write Secure Permissions
- In the free version, UbikiTouch can now be selected from the list of applications that can be launched from the menu

## 1.13.12 - 29/08/2024

- Fix bugs with main Service on Android 34

## 1.13.11 - 28/08/2024

- Update target API
- Various bug fixes and improvements

## 1.13.10 - 19/10/2023

- New Action: **Select all text** to select the entire text of the text area in focus
- New Action: **Copy text** to copy the current selection to the clipboard
- New Action: **Cut text** to cut the current selection to the clipboard
- Fixed a bug in importing from backup files
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/49?closed=1">1.13.9</a> - 22/06/2023

- Improved management of foldable Android devices

## 1.13.8 - 21/06/2023

- Various bug fixes and improvements

## 1.13.7 - 21/06/2023

- Improved cursor and tracker animations
- Various bug fixes and improvements

## 1.13.6 - 31/05/2023

- Fixed a bug in importing from backup files
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/48?closed=1">1.13.5</a> - 23/05/2023

- Various bug fixes and improvements

## 1.13.4 - 17/05/2023

- Improved management of triggers when the keyboard appears
- The backup files now include the name of the application
- Various bug fixes and improvements

## 1.13.3 - 15/05/2023

- New option:**Keep accessibility running** tries to restore the accessibility service if it is killed by the system (see **Required permission**)
- Better support for rooted devices
- Various bug fixes and improvements

## 1.13.2 - 03/05/2023

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/47?closed=1">1.13.1</a> - 27/04/2023

- Improved on-screen keyboard management
- Improved screen rotation management
- Improved display of available widgets
- Various bug fixes and improvements

## 1.13.0 - 17/04/2023

- New interface for adding and editing custom actions
- It is now possible to record custom actions of type "curve"
- Custom actions can now be represented by a cursor during their execution: this can be deactivated globally in **Custom action** / **Advanced settings** or individually for each action
- Support for the potential conflict with the tracker when a drag action is executed with Auto Cursor
- Redesign of animations
- New Action: **Turn off screen**
- Fixed bugs in the "Show left/right cursor" widget
- Fixed bugs in the "Temporarily disable triggers" actions
- Support for themed icons on Android 13

## <a href="https://github.com/toneiv/UbikiTouch/milestone/46?closed=1">1.12.13</a> - 06/12/2022

- New Action: **Adjust Volume (System, Media, Notification, Ringtone or Alarm) with slider** (see **Media actions**)
- New Action: **Adjust Brightness with slider** (see **Actions**)
- Ability to set the thickness of a trigger to a minimum value of 5px
- Ability to set the amplitude of bottom menu for curve or wave to a maximum value of 25% of the length of the screen
- Improved management of trigger rotation
- Various bug fixes and improvements

## 1.12.12 - 14/09/2022

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/45?closed=1">1.12.11</a> - 12/09/2022

- Improvement of the paste function
- Clarification in the presentation of custom actions
- New Actions: **Temporarily disable triggers for 5, 10 or 30s**

## 1.12.10 - 21/07/2022

- Fix bugs with keyboard behavior

## 1.12.9 - 11/07/2022

- Vibration strength can now be adjusted up to 500ms
- Various bug fixes and improvements

## 1.12.8 - 06/07/2022

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/44?closed=1">1.12.7</a> - 27/06/2022

- New Action: **Toggle Flashlight** (Android Marshmallow and up)
- New Action: **Scroll backward** and **Scroll forward** : can be used for example to scroll through a web page
- Ability to set the shape of the trigger (rectangle, rectangle with round corners, line) (see **Trigger look**)
- Ability to set the strength and colour of the halo for the sub-menu and the selected menu (see **Pie/Curve/Wave menu** / **Menu appearance**)
- Ability to set the strength and colour of the halo for different state of the tracker (see **Auto Cursor** / **Color**)
- Ability to use an intent to activate/deactivate the trigger of your choice (see **https://ubikitouch.toneiv.eu/faq** / **Intent / Tasker**)
- Ability to export and import a zip containing preferences and actions (see **Misc** / **Backup & restore**)

## 1.12.6 - 30/05/2022

- Various bug fixes and improvements

## 1.12.5 - 25/05/2022

- Various bug fixes and improvements

## 1.12.4 - 16/05/2022
- AutoCursor animations improvement
- Removal of separate services for the menu and custom actions
- Memory footprint and performance improvements
- Fixed: minor bug when recording custom actions

## 1.12.3 - 11/05/2022

- AutoCursor animations improvement
- Removal of separate services for the menu and custom actions
- Memory footprint and performance improvements

## 1.12.2 - 27/04/2022

- Performance improvements

## 1.12.1 - 25/04/2022

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/43?closed=1">1.12.0</a> - 08/04/2022

- New: auto click with pointer on first release after swipe (see **Auto Cursor** / **Behaviour** / **Auto click**)
- New: auto click with pointer after each move (see **Auto Cursor** / **Behaviour** / **Auto click**)
- New: possibility to adjust color of the tracker when auto click is on (See **Auto Cursor** / **Colors** / **Tracker auto-click color and transparency**)
- New: menu available on the tracker with following actions : copy text, toggle auto-click, close (See **Auto Cursor** / **Behaviour** / **Action on long click**, **Action on double click**, **Action when clicking outside while pressing the tracker**)
- New: **Copy text** action available through the tracker menu
- New: improved performance of the recent applications menu
- New: improved memory footprint of the application
- Fixed: bad behaviour of the Toggle Auto-rotate action
- Various bug fixes and improvements

## 1.11.5 - 10/03/2022

- New: improved compatibility with native Android navigation gestures
- Various bug fixes and improvements

## 1.11.4 - 27/02/2022

- Fixed: while using the cursor, on some devices, a significant delay could be observed when clicking on the tracker
- Various bug fixes and improvements

## 1.11.3 - 31/01/2022

- Fixed: a shift when manipulating the cursor could appear on some devices

## 1.11.2 - 15/01/2022

- Fixed: ability to define launcher in blacklist list
- Fixed: UbikiTouch now works on more system screens
- New: Ability to specify the location of the cursor on the screen when using the "Show left/right cursor" shortcut (see https://ubikitouch.toneiv.eu/faq#intent02)

## <a href="https://github.com/toneiv/UbikiTouch/milestone/42?closed=1">1.11.1</a> - 16/12/2021

- New: **Recent applications menu** position : the position of the menu on the screen is now configurable (see **Recent Apps** / **Size and appearance**)
- New: Action/application/shortcut selection screens are now filterable
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/41?closed=1">1.11.0</a> - 08/12/2021

- New: **Recent applications action** available: including the ability to set sound and vibration on click and long click, the ability to set a blacklist (application not to be displayed in the recent menu) as well as the ability to customise columns, rows and icon size
- New: vibration and sound can be set for trigger (see **Misc** / **Trigger sound and vibration**)
- New: vibration and sound can be set for menu (see **Misc** / **Menu sound and vibration**)
- New: vibration and sound can be set for cursor (see **Auto Cursor** / **Cursor sound and vibration**)

## 1.10.10 - 25/11/2021

- New: **Previous App** action can now be used instead of **Previous App Native** action
- New: Added information to fix the bug affecting the tab group view in **Google Chrome**: this is an option available in **Chrome** when an application uses the accessibility service (see in **Google Chrome** **Settings** / **Accessibility** / Uncheck **Simplified view for open tabs**)
- New: **Round corner on trigger** option : it is now possible to enable or disable this option. Disabling this option may address possible transparency issues on some devices. (see **Trigger** / **Trigger look**

## 1.10.9 - 16/10/2021

- Update **Google Play Billing Library** to 4.0.0

## <a href="https://github.com/toneiv/UbikiTouch/milestone/40?closed=1">1.10.8</a> - 11/10/2021

- Update Target **API level 30 (Android 11)**
- New: possibility to fix delay for the **Previous App Native** action (see **Choose Action** / **Actions** / **Previous App Native** then long click)
- New: **Fixed: top of the screen** option for **Vertical reference point** (see **Auto Cursor** / **Behaviour**)
- New: Option to temporarily turn off gestures when keyboard is showing (see **Misc** / **Keyboard Behaviour**)
- New: Option to show the nav bar when keyboard is showing (see **Misc** / **Keyboard Behaviour**)
- Fixed: backup and restore does not work for the fourth gesture set in the pro version

## <a href="https://github.com/toneiv/UbikiTouch/milestone/39?closed=1">1.10.7</a> - 01/07/2021

- New: possibility to reduce the long click delay of the cursor to 250 ms

## 1.10.6 - 29/04/2021

- Fixed: bug affecting icon color and transparency

## 1.10.5 - 28/04/2021

- Fixed: random crash when accessing custom actions screen
- Fixed: compatibility issue with backup and restore on **Android 11**
- Various bug fixes and improvements

## 1.10.4 - 22/03/2021

- New: possibility to add a feedback message to a custom text action (see **Custom Action**  / **Action** / **Edit**)
- Various bug fixes and improvements

## 1.10.3 - 11/03/2021

- Improved **Click & drag** functionality of the cursor
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/38?closed=1">1.10.2</a> - 10/03/2021

- New: possibility to customize angle for each menu item (see **Trigger** / **Menu actions**)
- New: possibility to add a glowing halo effect on menu and/or tracker
- Improvement in movement detection on triggers
- Fixed: paste function should now work on **Samsung Android 11**
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/37?closed=1">1.10.1</a> - 17/02/2021

- New: possibility to add several independent triggers
- New: possibility to assign click and/or long click action on triggers
- New: new cursor menu available
- New: simplified interface for positioning triggers
- New: possibility to choose delay for long click activation on the cursor
- New: Hungarian translation thanks to István Kriskó (istvan.krisko@gmail.com)
- Memory footprint improvements
- Performance improvements
- Various bug fixes and improvements
- Improvement in click, long click and drag detection with cursor
- Fixed: missing translations available again

## <a href="https://github.com/toneiv/UbikiTouch/milestone/36?closed=1">1.9.5</a> - 08/01/2021

- New:  possibility to choose action on cursor long click (none, long click, click, remove cursor)
- New:  possibility to choose action on cursor long click and drag (none, drag)
- New:  possibility to choose color for the cursor
- New : accessibility service for custom actions is no longer started automatically
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/35?closed=1">1.9.4</a> - 02/01/2021

- New : sound feedback can be added for click and/or long click on the menus (see **Misc** / **Sound and vibration**)
- New : triggers can be set to remain in portrait mode position (see **Misc** / **Rotation behaviour**)
- New : triggers can be set to appear only in portrait or lanscape mode (see **Misc** / **Rotation behaviour**)
- Improvement in custom actions recording process
- Improvement of pie ui fluidity
- Various bug fixes and improvements

## 1.9.3 - 09/12/2020

- New: cursor can be set to have no delay and thus remain on the screen until it is manually removed
- New: experimental semi-automatic method for granting **Write Secure Settings** permission via ADB using the WebADB API. See https://ubikitouch.toneiv.eu/adb in your browser.
- Improvement of the explanation tutorial to activate ADB

## 1.9.2 - 05/12/2020

- Fixed: crash in tuto screen for **4.4. android version**

## 1.9.1 - 04/12/2020

- Various bug fixes and improvements

## 1.9.0 - 02/12/2020

- Fixed: UbikiTouch menu is available again in settings screen in **Android 10**
- Overall efficiency and fluidity improvement
- Various bug fixes and improvements

## 1.8.1 - 20/11/2020

- Fixed : bug in the record process of swipe
- Various bug fixes and improvements

## 1.8.0 - 19/11/2020

- New: option to remove the cursor by flinging it on any side of the screen (see **Auto Cursor** / **Behaviour**)
- New: navigation drawer
- Enhancement of interface lisibility
- Various bug fixes and improvements

## 1.7.16 - 10/11/2020

- New: option to choose animation on tracker click
- Fixed: screenshots taken with the application could sometimes include the UbikiTouch menu
- Various bug fixes and improvements

## 1.7.15 - 05/11/2020

- New: improvement in custom actions management screen
- Various bug fixes and improvements

## 1.7.14 - 27/10/2020

- New: option to add a delay before executing a custom action (see **Custom Action** / **Edit** / **Waiting time before executing action**)
- New: option to hide **UbikiTouch is displaying over other apps** persistent notification (see **Misc**)
- Fixed: compatibility with latest **Google Review API**
- Fixed: error with classic and modern cursor icon in **Android 4.4**
- Various bug fixes and improvements

## 1.7.13 - 07/10/2020

- Various bug fixes and improvements

## 1.7.11 - 02/09/2020

- Fixed: increased blacklist compatibility (especially with games)

## 1.7.10 - 01/09/2020

- New: interface enhancements
- Various bug fixes and improvements

## 1.7.9 - 28/08/2020

- Fixed: unexpected crash in tutorial screens for **Android 4.4**

## 1.7.8 - 26/08/2020

- Fixed: on some devices, the purchase service for the Pro version was not working properly

## 1.7.7 - 24/08/2020

- Various bug fixes and improvements

## 1.7.6 - 09/08/2020

- Various bug fixes and improvements

## 1.7.5 - 08/08/2020

- New: improvement in compatibility with future **Android 11**
- Various bug fixes and improvements

## 1.7.4 - 06/08/2020

- New: option to choose size of the cursor
- New: option to choose shape of the cursor
- New: option to choose animation on cursor click
- New: live update of cursor and tracker when editing options
- Various bug fixes and improvements

## 1.7.3 - 28/07/2020

- New: ability to remove 250ms delay on click for the cursor (when **No Action on Double click** is selected)
- Various bug fixes and improvements

## 1.7.2 - 27/07/2020

- Various bug fixes and improvements

## 1.7.1 - 23/07/2020

- Fixed: curve menu did not disappear completely at rest

## 1.7.0 - 21/07/2020

- Enhancement of menus fluidity and response time
- New:  ability to specify curve shape: follow the touch or static (see **Wave/Curve settings** / **Animation**)
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/33?closed=1">1.6.0</a> - 06/07/2020

- New: ability to duplicate settings from one side to another (see **Trigger** / **Template**)
- New: ability to define action on double click on the tracker
- New: ability to define action on click outside the tracker
- New: ability to define action when clicking outside while pressing the tracker
- New: ability to define a vertical dynamic reference point for the tracker (see **Cursor** / **Vertical reference point**)
- Fixed: the cursor launched with shortcuts did not always reach the side
- Fixed: the cursor launched with shortcuts wasn't set properly on landcape mode

## 1.5.3 - 01/07/2020

- New:  min delay for disapperance of cursor set to 200ms
- New: 2 shortcuts, show cursor left and show cursor right

## <a href="https://github.com/toneiv/UbikiTouch/milestone/32?closed=1">1.5.2</a> - 29/06/2020

- Fixed: enhanced precision when dragging the cursor
- Fixed: prevents accidental clicks when dragging the cursor
- New:  possibility to choose the style for the tracker countdown
- New:  ability to precisely position the triggers as a percentage of the screen
- New:  live update of the trigger when changing its settings
- Fixed: menu was not displayed correctly on **Android 8.0**

## 1.5.1 - 25/06/2020

- Fixed: the cursor did not display correctly in landscape mode

## <a href="https://github.com/toneiv/UbikiTouch/milestone/31?closed=1">1.5.0</a> - 23/06/2020

- New: possibility to choose the sensitivity to cursor movement
- New: possibility to display the menu even if only one submenu is defined
- New: UbikiTouch is available when Quick Settings is displayed
- Overall efficiency and fluidity improvement

## 1.4.11 - 18/06/2020

- New: improved cursor drag functionality: ability to perform complex move
- New: animation when performing drag or move
- Fixed: cursor will not interact with triggers or tracker while moving
- Fixed: cursor stopped working unexpectedly with some devices
- Various bug fixes and improvements

## 1.4.10 - 14/06/2020

- Fixed: small bug with cursor trail

## 1.4.9 - 14/06/2020

- New: improved cursor trail fluidity
- New: added cursor trail effect
- New: cursor now available for **Android** Versions lower than **Nougat (24)**
- Fixed: less intrusive popup warning for Huawei devices

## 1.4.8 - 08/06/2020

- New: cursor compatibility mode to improve its operation with some versions of **Android**
- Fixed: the tracker was not correctly drawn when changing dimensions

## 1.4.7 - 02/06/2020

- New: cursor is now available in free version with limited features
- Fixed: add **Google Pay** exception

## <a href="https://github.com/toneiv/UbikiTouch/milestone/30?closed=1">1.4.6</a> - 26/05/2020

- New: 3s countdown in the tracker before disappearance
- New: trail effect on cursor
- New: option to disable trail effect on cursor
- New: option to show icon in the menu to access keyboard options when keyboard shows up
- New: tips and news to showcase features of the app
- Fixed: auto cursor set as default action was not working
- Fixed: improved management of long press in cursor

## 1.4.5 - 09/05/2020

- New: improved management of accessibility permissions activation
- Fixed: edge transparency on **Android 5.0**
- Various bug fixes and improvements

## 1.4.4 - 27/04/2020

- New: improved movement of the auto cursor to reach the sides more easily
- New: ability to make long clicks with auto cursor
- New: ability to make drag with auto cursor
- New: ability to cancel long click or drag by clicking with another finger outside of the tracker for auto cursor
- New: ability to close auto cursor by double clicking tracker
- New: ability to choose color for click and long click for auto cursor
- New: round corner for triggers
- New: improved management of icons color and transparency in menus
- Fixed: rare crash while creating db

## 1.4.2 - 22/04/2020

- Fixed: second action swipe and hold was not working correctly

## <a href="https://github.com/toneiv/UbikiTouch/milestone/29?closed=1">1.4.1</a> - 21/04/2020

- New: adjustable cursor size
- New: visualization of triggers while modifying their appearance
- New: option to immediately trigger the second action when the waiting time is reached
- New: improved Italian translation thanks to Andrea Bruzzesi (andrea.bruzzesi@gmail.com)
- Fixed: bug with auto cursor & auto-trigger
- Fixed: bug with pie ui and cursor behaviour

## 1.4.0 - 15/04/2020

- New: action **Auto cursor**
- Fixed: bug in tutorial

## 1.3.7 - 08/04/2020

- New: improvement of the fluidity of the menus
- New: improved reliability in the execution of custom actions

## 1.3.6 - 04/04/2020

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/28?closed=1">1.3.5</a> - 30/03/2020

- Fixed: under certain conditions, the **Pie menu** was not correctly released after use
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/27?closed=1">1.3.4</a> - 24/03/2020

- New: online FAQ available in Help Screen
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/26?closed=1">1.3.3</a> - 21/03/2020

- Fixed: launch action based on distance functionality was broken for some configurations
- Fixed: improved ui to enable/disable some permissions
- Fixed: improved ui when using slider
- Fixed: **UbikiTouch** now work in **Android Setting**
- Fixed: media actions for **Generic Music Player** fixed, they work now for all players
- Fixed: inconsistency in min value for drag tension in animation settings

## <a href="https://github.com/toneiv/UbikiTouch/milestone/25?closed=1">1.3.1</a> - 12/02/2020

- Fixed: incorrectly displayed message **This feature is not supported** for some actions
- Fixed: app unexpectedly getting killed in the background with some Samsung devices
- Fixed: stronger tile management
- New: 4 actions instead of 3 configurable in menus

## <a href="https://github.com/toneiv/UbikiTouch/milestone/24?closed=1">1.3.0</a> - 04/02/2020

- Fixed: with some devices, the application did not start at boot time even though it was configured for
- Fixed: with some devices, the service was unexpectedly killed when leaving the application
- Fixed: under certain conditions, the application hid the navigation bar when the device woke up while the current application was blacklisted
- Fixed: broken shortcuts icons
- Fixed: actions type (up, down, left, right, click...) wasn't properly ordered in treeview display
- Fixed: stronger tile management
- Fixed: stronger custom actions list management in settings
- New: 2 shortcuts, start and stop UbikiTouch
- New: root implementation for managing permissions
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/23?closed=1">1.2.6</a> - 08/01/2020

- Fixed: fixed an error preventing to export the bin file of the actions
- Fixed: the triggers were sometimes inaccessible in immersive mode with the hidden navbar, now all triggers are available when using applications such as YouTube, Netflix, …
- Fixed: under rare conditions, the navigation bar could be erroneously hidden when the screen is switched on
- Fixed: under rare conditions, the menu icons were not correctly removed when the screen was rotated
- Fixed: pulse animations on the settings screen will disappear after a few days
- Various bug fixes and improvements

## 1.2.5 - 12/12/2019

- Fixed: rare crash on tuto screens
- Fixed: on some smartphone models the application would not restart after a reboot
- Various bug fixes and improvements

## 1.2.4 - 04/12/2019

- New: restore option in blacklisted app management
- New: Persian/Farsi translation thanks to Amin Shabanpour
- Fixed: rare exception while switching foreground app

## 1.2.3 - 06/11/2019

- Fixed: crash when opening settings for bottom curve size
- New: improvement in blacklisted app management

## 1.2.2 - 01/11/2019

- Fixed: auto-triggering left and right wasn't properly disabled

## 1.2.1 - 31/10/2019

- Fixed: crash during fresh installation

## <a href="https://github.com/toneiv/UbikiTouch/milestone/22?closed=1">1.2.0</a> - 31/10/2019

- New: detection of clicks on the trigger zone and propagation to the elements below
- New: option to block physical buttons
- New: configurable distance for the visibility of the secondary action
- New: configurable waiting time for the visibility of the secondary action
- New: add search in preferences
- New: ui redesign
- Updated ui with latest Material specification
- Fixed: lowered auto-trigger threshold

## <a href="https://github.com/toneiv/UbikiTouch/milestone/21?closed=1">1.0.0</a> - 08/10/2019

- Improved stability and performances
- New: option to vibrate on short press
- New: option to show unselected waves in **Wave Ui**
- New: option to choose type of action : **click**, **long click**, **swipe top**, **swipe bottom**, **swipe left**, **swipe right**
- New: option to record a swipe
- New: option to edit actions to change type (**click**, **long click**, **swipe**), duration or coordinates
- New: option to copy action as child or sibling

## <a href="https://github.com/toneiv/UbikiTouch/milestone/20?closed=1">0.9.18</a> - 05/09/2019

- New: wildcards can be used in actions to identify resources (edit icon on text action)
- New: shortcuts to show/hide Navigation Bar
- New: option to show navbar when current app is in blacklist
- Fixed: rare exception while updating menu view
- Fixed: UbikiTouch enables itself while switching rotation
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/UbikiTouch/milestone/19?closed=1">0.9.17</a> - 03/08/2019

- Fixed: height of bottom menu was not correctly calculated after toggling navbar

## <a href="https://github.com/toneiv/UbikiTouch/milestone/18?closed=1">0.9.16</a> - 03/08/2019

- Fixed: bug in intro with Chinese translation
- New: shortcut to toggle navbar

## <a href="https://github.com/toneiv/UbikiTouch/milestone/17?closed=1">0.9.15</a> - 02/08/2019

- Fixed: bottom trigger was not disabled on certains circonstances
- Fixed: rare exception while updating trigger view
- New: ability to define custom icon for each action (from a pack or from your device)
- New: ability to define color of icons for each trigger
- New: ability to copy the menu from right to left and vice versa
- New: tile to hide/show navbar
- New: Chinese translation thanks to Ein Verne &lt;i@einverne.info&gt;

## <a href="https://github.com/toneiv/UbikiTouch/milestone/16?closed=1">0.9.14</a> - 18/07/2019

- Fixed: shortcut actions was not correctly saved
- New: ability to define default action for each application

## <a href="https://github.com/toneiv/UbikiTouch/milestone/15?closed=1">0.9.13</a> - 10/07/2019

- Fixed: rare crash with Pie Menu
- Fixed: some devices recognized as emulator

## <a href="https://github.com/toneiv/UbikiTouch/milestone/14?closed=1">0.9.12</a> - 08/07/2019

- Fixed: Actions were deleted when importing settings
- Various bug fixes

## <a href="https://github.com/toneiv/UbikiTouch/milestone/13?closed=1">0.9.11</a> - 06/07/2019

- Fixed: "prevent bottom keyboard conflicts" could not be disabled

## <a href="https://github.com/toneiv/UbikiTouch/milestone/12?closed=1">0.9.10</a> - 01/07/2019

- New: presets available to define triggers and menu in one click
- New: ability to choose the menu origin point: contact point, screen center or trigger center
- New: separate options for left, right and bottom triggers
- New: triggering chosen action when the finger reaches the swipe length set without lifting the finger. Warning, this will not work with a "Coordinate action", in this case the action is only triggered when the finger is lift.
- New: option to keep bottom trigger active with keyboard
- New: option to follow system vibration pattern
- New: paste clipboard action
- New: navigation bar is automatically restore if needed on lock screen
- Improvement: better management in navigation bar
- Improvement: better management of the triggering of side actions when the finger is close to the edge for the bottom trigger
- Ukrainian translation thanks to Alex Bass <zokibada@gmail.com>
- Fixed: trigger area appeared for a short period of time on restart although autostart is disabled
- Various bug fixes

## <a href="https://github.com/toneiv/UbikiTouch/milestone/11?closed=1">0.9.7</a> - 14/06/2019

- Fixed: rare exception when trigger area is moved with keyboard

## <a href="https://github.com/toneiv/UbikiTouch/milestone/10?closed=1">0.9.6</a> - 13/06/2019

- Fixed: trigger area length getting increased when keyboard is opened
- Fixed: russian translation not recognized

## <a href="https://github.com/toneiv/UbikiTouch/milestone/9?closed=1">0.9.5</a> - 13/06/2019

- Russian translation thanks to Игорь Иринин <vinodel73@gmail.com>

## <a href="https://github.com/toneiv/UbikiTouch/milestone/8?closed=1">0.9.4</a> - 12/06/2019

- "Recent apps" fixed to be faster
- Added shortcuts to make automation functions accessible to third-party applications
- Various corrections in translations
- Fixed for "Protected Apps" setting on Huawei phones
- Various bug fixes

## <a href="https://github.com/toneiv/UbikiTouch/milestone/7?closed=1">0.9.3</a> - 07/06/2019

- Fixed for rare crash in "Wave menu"
- Fixed for rare crash while saving data in db
- Various bug fixes

## <a href="https://github.com/toneiv/UbikiTouch/milestone/6?closed=1">0.9.2</a> - 03/06/2019

- Default edge height ratio change from 80% to 60% to avoid faulty interaction with keyboard
- Improved configuration and management of night mode

## <a href="https://github.com/toneiv/UbikiTouch/milestone/5?closed=1">0.9.1</a> - 31/05/2019

- New Action: Lock screen (Android Pie and up)
- New Action: Take screenshot (Android Pie and up)

## <a href="https://github.com/toneiv/UbikiTouch/milestone/4?closed=1">0.9.0</a> - 28/05/2019

- New Toggle Action: Auto brightness on off
- New Media Action: Open volume dialogue

## <a href="https://github.com/toneiv/UbikiTouch/milestone/3?closed=1">0.8.6</a> - 20/05/2019

- Bug fixes for Oppo and Huawei in System Manager access
- Corrected tablet device compatibility
- Edited home icon
- Various bug fixes

## <a href="https://github.com/toneiv/UbikiTouch/milestone/2?closed=1">0.8.5</a> - 17/05/2019

- Back button added to the tutorial
- More explicit transparency settings
- Gestures now works in Settings app
- Quick Settings added

## <a href="https://github.com/toneiv/UbikiTouch/milestone/1?closed=1">0.8.4</a> - 13/05/2019

- Options availability in the free version
- Bug fixes and performance improvements

## 0.8.3 - 06/05/2019

- First open beta version
