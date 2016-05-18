ModernUI for Asm Design Document
================================


## Project Goals

For years, new control types and UI designs for operating system and web have progressed, whilst older win32 base controls which are used by win32 assemblers (masm32 etc) have remained untouched. The ModernUI project has been created to help modernize these existing controls and add to them. The main goals of the project are:

* Provide a modern update to existing win32 base class visual controls.
* Add new control types to reflect newer UI/UX design influences.
* Emulate control types from UWP, WPF, .Net & Web 2.0 platforms.


### Functions/Procedures

* Public functions should be prefixed with the `MUI` (ModernUI) abbreviation
* Private functions should be prefixed with `_MUI_`
 
As a guideline, long code can be placed in their own procedure. Typically this might be for processing `WM_` messages (`WM_PAINT`) or where it helps readability.

### Variables
Variables should be prefixed with Hungarian notation where possible

### Control Libraries

* Control libraries should be prefixed with `ModernUI_` and then the name of the control.
* All controls should use there own include (.inc) file that has there own function prototypes, constants and global data variables (if applicable)
* The ModernUI.lib contains the main helper and utility functions for other MUI controls to use.
* The ModernUI.inc contains global constants used with the MUI framework.

### Use of ModernUI
The inclusion of the ModernUI.inc and ModernUI.lib is required plus at a minimum one other control library and its own include file.

### Control Library Properties & Themes
The functions: `MUIGetExtProperty`, `MUISetExtProperty`, `_MUIGetIntProperty`, `_MUISetIntProperty` and the equivalent custom messages can be used to get and set property values for a ModernUI Control. Typically these relate to colours and fonts and other various attributes of the control.

### Control Properties

The `cbWndExtra` field of the [WNDCLASSEX](https://msdn.microsoft.com/en-us/library/windows/desktop/ms633577%28v=vs.85%29.aspx) structure  is used for storing pointers to two blocks of memory. One is for internal properties relating to the control, the second is for public exposed properties that can be set by the user. `cbWndExtra` should be set to 8 at a minimum to accommodate this when registering the new controls class.

Memory for both should be allocated during control creation (`WM_CREATE` or `WM_NCCREATE`) or after control creation, but before returning the control handle back to the user.
 
The pointer to the block of memory for storing internal properties is stored at `cbWndExtra +0` and the pointer to the block of memory for storing external properties is stored at `cbWndExtra +4`
 
Internal properties (to be changed by control developer) are defined as constant values which can be passed to the `_MUIGetIntProperty` / `_MUISetIntProperty` functions.

External properties (allowed to be changed by end-user) are defined as constant values which can be passed to the `MUIGetExtProperty` / `MUISetExtProperty` functions.

 
Each control should define there list of properties in their own include file for the user to reference.
