# ModernUI_TrayMenu Control

## TrayMenu Functions

### MUITrayMenuRegister 
*Description*: Registers the main ModernUI_TrayMenu class. Use '**ModernUI_TrayMenu**' as class in RadASM custom class control.

*Parameters*: None

### MUITrayMenuCreate 
*Description*: Creates a new ModernUI_TrayMenu control. Returns in `eax` the handle of the control if successfully created.

*Parameters*:  `hWndParent`, `hTrayMenuIcon`, `lpszTooltip`, `dwMenuType`, `dwMenu`, `dwOptions`, `hWndExtra`

### MUITrayMenuSetProperty
*Description*: Sets a specified property of the ModernUI_TrayMenu control with a value.

*Parameters*: `hModernUI_TrayMenu`, `dwProperty`, `dwPropertyValue`

### MUITrayMenuGetProperty
*Description*: Retrieves the value of a specified ModernUI_TrayMenu control property.

*Parameters*: `hModernUI_TrayMenu`, `dwProperty`

### MUITrayMenuAssignMenu
*Description*: Assigns a previously created menu handle to the ModernUI_TrayMenu control.

*Parameters*: `hModernUI_TrayMenu,` `dwMenuType`, `dwMenu`

### MUITrayMenuSetTrayIcon
*Description*: Sets the icon for the ModernUI_TrayMenu control. This icon shows in the notification system tray.

*Parameters*: `hModernUI_TrayMenu`, `hTrayIcon`

### MUITrayMenuSetTooltipText
*Description*: Sets the tooltip text for the TrayMenu icon in the notification system tray.

*Parameters*: `hModernUI_TrayMenu`, `lpszTooltip`

### MUITrayMenuEnableMenuItem
*Description*: Enables a menu item.

*Parameters*: `hModernUI_TrayMenu`, `MenuItemID`

### MUITrayMenuDisableMenuItem
*Description*: Disabled a menu item.

*Parameters*: `hModernUI_TrayMenu`, `MenuItemID`

### MUITrayMenuChangeMenuItemState
*Description*: Changes menu item state.

*Parameters*: `hModernUI_TrayMenu`, `MenuItemID`, `MenuItemState`

### MUITrayMenuSetMenuItemText
*Description*: Sets/changes the text for the menu item.

*Parameters*: `hModernUI_TrayMenu`, `MenuItemID`, `lpszMenuItemText`

### MUITrayMenuHideTrayIcon
*Description*: Hide tray icon.

*Parameters*: `hModernUI_TrayMenu`

### MUITrayMenuShowTrayIcon
*Description*: Show tray icon.

*Parameters*: `hModernUI_TrayMenu`

### MUITrayMenuShowNotification
*Description*: Show a notification tip over the tray icon with a message.

*Parameters*: `hModernUI_TrayMenu`, `lpszNotificationMessage`, `lpszNotificationTitle`, `dwTimeout`, `dwStyle`

### MUITrayMenuSetTrayIconText
*Description*: Creates a transparent icon with text. Useful for percentages, degrees or other text information.

*Parameters*: `hModernUI_TrayIcon`, `lpszText`, `lpszFont`, `dwTextColorRGB`

*Tray Icon Functions (standalone - no menu):*

### MUITrayIconCreate
*Description*: Create a standalone tray icon without a menu.

*Parameters*: `hWndParent`, `dwTrayIconResID`, `hTrayIcon`, `lpszTooltip` - Returns in eax hModernUI_TrayIcon

### MUITrayIconDestroy
*Description*: Destroys a standalone tray icon

*Parameters*: `hModernUI_TrayIcon`

### MUITrayIconSetTrayIcon
*Description*: Sets/changes the standalone tray icon.

*Parameters*: `hModernUI_TrayIcon`, `hTrayIcon`

### MUITrayIconSetTooltipText
*Description*: Sets/changes the tooltip text of a standalone tray icon.

*Parameters*: `hModernUI_TrayIcon`, `lpszTooltip`

### MUITrayIconShowNotification
*Description*: Notification with a message to show over the standalone tray icon.

*Parameters*: `hModernUI_TrayIcon`, `lpszNotificationMessage`, `lpszNotificationTitle`, `dwTimeout`, `dwStyle`

## TrayMenu Styles

The TrayMenu control supports a number of style flags (defined in the .inc include file) that allow you to customize the behaviour of the control.

**Tray Menu Type:** 
Used with the`dwMenuType` parameter of the `TrayMenuCreate` and `TrayMenuAssignMenu` functions

- `MUITMT_MENUDEFER` - Specifies that the `dwMenu` parameter of  is `TrayMenuCreate` and `TrayMenuAssignMenu` functions is ignored. Typically used to defer the attachment of a menu till later after the control has been created.
- `MUITMT_POPUPMENU` - Specifies that the `dwMenu` parameter is a handle to a menu created with a call to CreatePopupMenu.
- `MUITMT_MENUITEMS` - Specifies that the `dwMenu` parameter  is a pointer to a list of `MUITMITEM` structures used to build a menu from. Thel macros: MUITRAYMENU, MUITRAYMENU_ITEM and MUITRAYMENU_END are provided for ease of creating a menu using this `MUITMITEM` structure.
- `MUITMT_NOMENUEVER` - Specifies that no menu is ever added to the icon at any point.

**Tray Menu Style:**
Used with the `dwStyle` parameter  of the `TrayMenuCreate` function

- `MUITMS_DEFAULT` - Default style
- `MUITMS_MINONCLOSE` - Minimizes parent window when close clicked
- `MUITMS_HIDEIFMIN` - Hide parent window when minimized
- `MUITMS_HWNDEXTRA` - Use `@TrayMenuExtraWndHandle` property for the handle to use as the window to process for hiding/showing, instead of the default parent window to the TrayMenu control..

**Tray Menu Notification Icon:**
Used with the `dwStyle` of  the `MUITrayIconShowNotification' function

- `MUITMNI_NONE` - No icon.
- `MUITMNI_INFO` - An information icon.
- `MUITMNI_WARNING` - A warning icon.
- `MUITMNI_ERROR` - An error icon.

## TrayMenu Properties

- `@TrayMenuIcon` - hIcon to display in tray
- `@TrayMenuTooltipText` - lpszText to display over icon in tray
- `@TrayMenuVisible` - bool visible = TRUE/FALSE
- `@TrayMenuType` - Tray Menu Type: `MUITMT_MENUDEFER`, `MUITMT_POPUPMENU`, `MUITMT_MENUITEMS`, or `MUITMT_NOMENUEVER`
- `@TrayMenuHandleMenu` - hMenu
- `@TrayMenuExtraWndHandle` - hWnd extra window handle to use for restoring a main window that isnt parent to current child window that TrayMenu is based on.
