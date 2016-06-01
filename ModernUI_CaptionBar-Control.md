## ModernUI_CaptionBar Control
![MUICaptionBar](http://s20.postimg.org/d2c17bv4t/MUICaption_Bar.png)

The CaptionBar is a control that comprises a rectangle containing the caption text or title of the window / dialog, along with one or more system buttons. System buttons are typically minimize, maximize/restore and close.

The CaptionBar control is automatically aligned to the top of the window / dialog, and spans the width of it. The control will automatically adjust the width when the window / dialog is resized, via the system buttons (min/max/restore), double clicking the CaptionBar itself (toggles between maximized and restored) or programmatically via ShowWindow or other win32 api calls.

The CaptionBar can be added to your projects in two ways:

* Calling the MUICaptionBarCreate function. Ideally call this in the WM_INITDIALOG handler.
* Calling the MUICaptionBarRegister function before your dialog is created (at start of program for example), and placing a custom resource class with the name of 'ModernUI_CaptionBar' in your resource file (if using RadASM, you can add a custom control via the resource editor and update the class name field)

### CaptionBar Styles
The CaptionBar control supports a number of style flags (defined in the .inc include file) that allow you to customize the behaviour of the control, what system buttons to include, alignment of caption text etc.

```
MUICS_LEFT                  EQU 0h   ; left align caption bar text
MUICS_CENTER                EQU 1h   ; center align caption bar text
MUICS_NOMINBUTTON           EQU 2h   ; no minimize button
MUICS_NOMAXBUTTON           EQU 4h   ; no maximize/restore button
MUICS_NOCLOSEBUTTON         EQU 8h   ; no close button
MUICS_REDCLOSEBUTTON        EQU 10h  ; close button uses win8+ red background color
```

### CaptionBar Properties
The CaptionBar control supports a number of Properties for changing attributes such as text and background colours, and colours to use when the mouse moves over the system buttons.

```
@CaptionBarTextColor        EQU 0   ; Text color for caption text and system buttons (min/max/restore/close)
@CaptionBarTextFont	    EQU 4   ; Font for caption text
@CaptionBarBackColor        EQU 8   ; Background color of caption and system buttons
@CaptionBarBtnTxtRollColor  EQU 12  ; Text color for system buttons when mouse moves over them
@CaptionBarBtnBckRollColor  EQU 16  ; Background color for system buttons when mouse moves over them
```

Properties can be read or changed by using the `MUICaptionBarGetProperty` and `MUICaptionBarSetProperty` functions

For example to change the background color of the caption and system buttons:

```
Invoke MUICaptionBarCreate, hWin, Addr AppName, 32d, IDC_CAPTIONBAR, MUICS_LEFT or MUICS_REDCLOSEBUTTON
mov hCaptionBar, eax
Invoke MUICaptionSetProperty, hCaptionBar, @CaptionBarBackColor, MUI_RGBCOLOR(128,128,128) ; changes it to a greyish color
```