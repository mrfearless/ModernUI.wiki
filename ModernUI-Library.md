## ModernUI Functions

<details><summary markdown="span">ModernUI Base Functions</summary>


<details><summary markdown="span">MUIGetExtProperty</summary>

*Description*: Get a specified property from the *external* properties structure. Properties are defined as equates and are actually offsets into the memory location used to store the properties. 

*Parameters*: `hControl`, `dwProperty`</details>

<details><summary markdown="span">MUISetExtProperty</summary>

*Description*: Set a specified property with a value, which is stored in the *external* properties structure. Properties are defined as equates and are actually offsets into the memory location used to store the properties.

*Parameters*: `hControl`, `dwProperty`, `dwPropertyValue`</details>

<details><summary markdown="span">MUIGetIntProperty</summary>

*Description*: Get a specified property from the *internal* properties structure. Properties are defined as equates and are actually offsets into the memory location used to store the properties. 

*Parameters*: `hControl`, `dwProperty`</details>

<details><summary markdown="span">MUISetIntProperty</summary>

*Description*: Set a specified property with a value, which is stored in the *internal* properties structure. Properties are defined as equates and are actually offsets into the memory location used to store the properties.

*Parameters*: `hControl`, `dwProperty`, `dwPropertyValue`</details>

</details>

<details><summary markdown="span">ModernUI Memory Functions</summary>


**MUIAllocMemProperties**

*Description*: Allocates memory for the internal or external properties storage - typically during `WM_CREATE`event and this memory is freed by calla to the `MUIFreeMemProperties` function during `WM_DESTROY` event.

*Parameters*: `hControl`, `cbWndExtraOffset`, `dwSizeToAllocate`

**MUIFreeMemProperties**

*Description*: Frees memory allocated via the `MUIAllocMemProperties` function. Used at the `WM_DESTROY` event typically. Make sure any cleanup routines are called before freeing any memory.

*Parameters*: `hControl`, `cbWndExtraOffset`

**MUIAllocStructureMemory**

*Description*: Dynamically allocates (or reallocates) memory for a specified array of structures and auto increments the total items in the array, and returns a pointer to the new current item in the array of structures.

*Parameters*: `dwPtrStructMem`, `TotalItems`, `ItemSize`

</details>

<details><summary markdown="span">ModernUI GDI  Functions</summary>


**MUIGDIDoubleBufferStart**

*Description*: 

*Parameters*: `hWin`, `hdcSource`, `lpHDCBuffer`, `lpClientRect`, `lphBufferBitmap`

**MUIGDIDoubleBufferFinish**

*Description*: 

*Parameters*: `hdcBuffer`, `hBufferBitmap`, `hBitmapUsed`, `hFontUsed`, `hBrushUsed`, `hPenUsed`

**MUIGDIBlend**

*Description*: 

*Parameters*: `hWin`, `hdc`, `dwColor`, `dwBlendLevel`

**MUIGDIBlendBitmaps**

*Description*: 

*Parameters*: `hBitmap1`, `hBitmap2`, `dwColorBitmap2`, `dwTransparency`

**MUIGDIStretchBitmap**

*Description*: 

*Parameters*:  `hBitmap`, `lpBoundsRect`, `lpdwBitmapWidth`, `lpdwBitmapHeight`, `lpdwX`, `lpdwY`

**MUIGDIStretchImage**

*Description*: 

*Parameters*: `hImage`, `dwImageTyp`e, `lpBoundsRect`, `lpdwImageWidth`, `lpdwImageHeight`, `lpdwImageX`, `lpdwImageY`

**MUIGDIRotateCenterBitmap**

*Description*: 

*Parameters*: `hWin`, `hBitmap`, `dwAngle`, `dwBackColor`

**MUIGDIPaintFill**

*Description*: 

*Parameters*: `hdc`, `lpFillRect`, `dwFillColor`

**MUIGDIPaintFrame**

*Description*: 

*Parameters*: `hdc`, `lpFrameRect`, `dwFrameColor`, `dwFrameStyle`

</details>

<details><summary markdown="span">ModernUI GDIPlus  Functions</summary>


**MUIGDIPlusStart**

*Description*: Wrapper for GDIPlus startup.

*Parameters*: None

**MUIGDIPlusFinish**

*Description*:  Wrapper for GDIPlus shutdown.

*Parameters*: None

MUIGDIPlusDoubleBufferStart

*Description*: 

*Parameters*: hWin, pGraphics, lpBitmapHandle, lpGraphicsBuffer

**MUIGDIPlusDoubleBufferFinish**

*Description*: 

*Parameters*: hWin, pGraphics, hBitmap, pGraphicsBuffer

**MUIGDIPlusRotateCenterImage**

*Description*: 

*Parameters*: hImage, fAngle

**MUIGDIPlusPaintFill**

*Description*: 

*Parameters*: pGraphics, lpFillGdipRect, dwFillColor

**MUIGDIPlusPaintFillI**

*Description*: 

*Parameters*: pGraphics, lpFillRectI, dwFillColor

**MUIGDIPlusPaintFrame**

*Description*: 

*Parameters*: pGraphics, lpFrameGdipRect, dwFrameColor, dwFrameStyle

**MUIGDIPlusPaintFrameI**

*Description*: 

*Parameters*: pGraphics, lpFrameRectI, dwFrameColor, dwFrameStyle

**MUILoadPngFromResource**

*Description*: 

*Parameters*: hWin, dwInstanceProperty, dwProperty, idPngRes

**MUIGDIPlusRectToGdipRect**

*Description*: 

*Parameters*: lpRect, lpGdipRect

</details>

<details><summary markdown="span">ModernUI Painting And Color Functions</summary>


**MUIPaintBackground**

*Description*: Paints the background color of a dialog or window a specified RGB color and also a border for the window in a specified RGB color. The `MUI_RGBCOLOR` macro is provided for ease of use.

*Parameters*: `hDialogWindow`, `dwBackColor`, `dwBorderColor`

**MUIPaintBackgroundImage**

*Description*: Similar to `MUIPaintBackground` function, but allows painting of an image as well and specifies the location of the image with the `dwImageLocation` parameter, values can be one of the following: `MUIIL_CENTER`, `MUIIL_BOTTOMLEFT`, `MUIIL_BOTTOMRIGHT`, `MUIIL_TOPLEFT`, `MUIIL_TOPRIGHT`, `MUIIL_TOPCENTER`, or `MUIIL_BOTTOMCENTER`. Image types can be one of the following values: `MUIIT_NONE`, `MUIIT_BMP`,`MUIIT_ICO`, or `MUIIT_PNG`. 

*Parameters*: `hDialogWindow`, `dwBackColor`, `dwBorderColor`, `hImage`, `dwImageType`, `dwImageLocation`

**MUIGetParentBackgroundColor**

*Description*: Retrieves the background color of the parent window and returns the value in `eax` as an RGB value. Useful for other controls to default to a particular color based on parents background color.

*Parameters*: `hControl`

**MUIGetParentBackgroundBitmap**

*Description*: Attemps to retrieve the background, as a bitmap (returns `hBitmap` in `eax`), of the parent control, relative to the child control. Useful for faking transparency effects in the child control.

*Parameters*: `hControl`

</details>

<details><summary markdown="span">ModernUI Window/Dialog Functions</summary>


**MUIApplyToDialog**
*Description*: Applies the ModernUI style to a dialogbox, which is a borderless window and removes the titlebar, system box, min, max, resore and exit buttons. Setting a modern looking caption and min, max, restore and exit buttons and can be achieved with the `ModernUI_CaptionBar` control. dwDropbShadow and dwClipping are parameters for enabling/disabling drop shadows and/or clipping by passing `TRUE` or `FALSE`.

*Parameters*: `hDialogWindow`, `dwDropShadow`, `dwClipping`

**MUICenterWindow**

*Description*: Centers a window relative to another window's position.

*Parameters*: `hWndChild`, `hWndParent`

**MUIGetParentRelativeWindowRect**

*Description*: 

*Parameters*: 

</details>

<details><summary markdown="span">ModernUI Region Functions</summary>


**MUILoadRegionFromResource**

*Description*: Loads a GDI region that is stored as `RC_DATA` in a resource. On return the variables pointed to by the`lpRegion`,  and `lpdwSizeRegion` parameters will contain the pointer to the region and the size of the region. The region can be used to make custom window shapes for controls or dialog windows.

*Parameters*: `hInstance`, `idRgnRes`, `lpRegion`, `lpdwSizeRegion`

**MUISetRegionFromResource**

*Description*: Loads a region from a resource (similar to the `MUILoadRegionFromResource` function) and sets the region to the window specified by the `hWin` parameter. Additionally creates a copy of the region and returns this to the variable pointed to by the `lpdwCopyRgn` parameter - for use with drawing frame borders for example.

*Parameters*: `hWin`, `idRgnRes`, `lpdwCopyRgn`, `bRedraw`

</details>

<details><summary markdown="span">ModernUI Font Functions</summary>


**MUIPointSizeToLogicalUnit**

*Description*: Converts point sizes to logical units. Typically used for converting font sizes to logical units.

*Parameters*:; `hControl`, `dwPointSize`

</details>

<details><summary markdown="span">ModernUI Image Functions</summary>


**MUIGetImageSize**

*Description*: Gets the image size of the specified image, based on the specified type: icon, bitmap or png. Width and Height are returned into the variables pointed to by the `lpdwImageWidth` and `lpdwImageHeight` parameters if successful.

*Parameters*: `hImage`, `dwImageType`, `lpdwImageWidth`, `lpdwImageHeight`

**MUIGetImageSizeEx**

*Description*: 

*Parameters*: 

**MUICreateIconFromMemory**

*Description*: Create an icon from data stored in memory. Typically defined in the `.data` section as a variable with a sequence of binary data. Use `bin2dbex` from masm32 package to generate the byte sequence required.

*Parameters*: `pIconData`, `iIcon`

**MUICreateCursorFromMemory**

*Description*: 

*Parameters*: 

**MUICreateBitmapFromMemory**

*Description*: 

*Parameters*: 

**MUILoadBitmapFromResource**

*Description*: 

*Parameters*: 

**MUILoadIconFromResource**

*Description*: 

*Parameters*: 

**MUILoadImageFromResource**

*Description*: 

*Parameters*: 

</details>

<details><summary markdown="span">ModernUI DPI Functions</summary>

</details>


<details><summary markdown="span">ModernUI Macros</summary>

### ModernUI Macros

<details><summary markdown="span"><code>MUI_ARGBCOLOR</code></summary>

```
MUI_ARGBCOLOR MACRO alpha, red, green, blue
   EXITM < alpha SHL 24 OR red SHL 16 OR green SHL 8 OR blue >
ENDM
```

</details>

<details><summary markdown="span"><code>AlphaRGB</code></summary>

```
AlphaRGB MACRO alpha, red, green, blue
   EXITM < alpha SHL 24 OR red SHL 16 OR green SHL 8 OR blue >
ENDM
```

</details>

<details><summary markdown="span"><code>MUI_RGBCOLOR</code></summary>

```
MUI_RGBCOLOR MACRO red:REQ, green:REQ, blue:REQ
   EXITM < red or green shl 8 or blue shl 16 >
ENDM
```

</details>

<details><summary markdown="span"><code>RGB</code></summary>

```
RGB MACRO red:REQ, green:REQ, blue:REQ
   EXITM < red or green shl 8 or blue shl 16 >
ENDM
```

</details>

</details>