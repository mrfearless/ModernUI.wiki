## ModernUI Functions

### ModernUI Base Functions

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


### ModernUI Memory Functions

<details><summary markdown="span">MUIAllocMemProperties</summary>

*Description*: Allocates memory for the internal or external properties storage - typically during `WM_CREATE`event and this memory is freed by calla to the `MUIFreeMemProperties` function during `WM_DESTROY` event.

*Parameters*: `hControl`, `cbWndExtraOffset`, `dwSizeToAllocate`</details>

<details><summary markdown="span">MUIFreeMemProperties</summary>

*Description*: Frees memory allocated via the `MUIAllocMemProperties` function. Used at the `WM_DESTROY` event typically. Make sure any cleanup routines are called before freeing any memory.

*Parameters*: `hControl`, `cbWndExtraOffset`</details>

<details><summary markdown="span">MUIAllocStructureMemory</summary>

*Description*: Dynamically allocates (or reallocates) memory for a specified array of structures and auto increments the total items in the array, and returns a pointer to the new current item in the array of structures.

*Parameters*: `dwPtrStructMem`, `TotalItems`, `ItemSize`</details>


### ModernUI GDI  Functions

<details><summary markdown="span">MUIGDIDoubleBufferStart</summary>

*Description*: 

*Parameters*: `hWin`, `hdcSource`, `lpHDCBuffer`, `lpClientRect`, `lphBufferBitmap`</details>

<details><summary markdown="span">MUIGDIDoubleBufferFinish</summary>

*Description*: 

*Parameters*: `hdcBuffer`, `hBufferBitmap`, `hBitmapUsed`, `hFontUsed`, `hBrushUsed`, `hPenUsed`</details>

<details><summary markdown="span">MUIGDIBlend</summary>

*Description*: 

*Parameters*: `hWin`, `hdc`, `dwColor`, `dwBlendLevel`</details>

<details><summary markdown="span">MUIGDIBlendBitmaps</summary>

*Description*: 

*Parameters*: `hBitmap1`, `hBitmap2`, `dwColorBitmap2`, `dwTransparency`</details>

<details><summary markdown="span">MUIGDIStretchBitmap</summary>

*Description*: 

*Parameters*:  `hBitmap`, `lpBoundsRect`, `lpdwBitmapWidth`, `lpdwBitmapHeight`, `lpdwX`, `lpdwY`</details>

<details><summary markdown="span">MUIGDIStretchImage</summary>

*Description*: 

*Parameters*: `hImage`, `dwImageTyp`e, `lpBoundsRect`, `lpdwImageWidth`, `lpdwImageHeight`, `lpdwImageX`, `lpdwImageY`</details>

<details><summary markdown="span">MUIGDIRotateCenterBitmap</summary>

*Description*: 

*Parameters*: `hWin`, `hBitmap`, `dwAngle`, `dwBackColor`</details>

<details><summary markdown="span">MUIGDIPaintFill</summary>

*Description*: 

*Parameters*: `hdc`, `lpFillRect`, `dwFillColor`</details>

<details><summary markdown="span">MUIGDIPaintFrame</summary>

*Description*: 

*Parameters*: `hdc`, `lpFrameRect`, `dwFrameColor`, `dwFrameStyle`</details>


### ModernUI GDIPlus  Functions

<details><summary markdown="span">MUIGDIPlusStart</summary>

*Description*: Wrapper for GDIPlus startup.

*Parameters*: None</details>

<details><summary markdown="span">MUIGDIPlusFinish</summary>

*Description*:  Wrapper for GDIPlus shutdown.

*Parameters*: None</details>

<details><summary markdown="span">MUIGDIPlusDoubleBufferStart</summary>

*Description*: 

*Parameters*: hWin, pGraphics, lpBitmapHandle, lpGraphicsBuffer</details>

<details><summary markdown="span">MUIGDIPlusDoubleBufferFinish</summary>

*Description*: 

*Parameters*: hWin, pGraphics, hBitmap, pGraphicsBuffer</details>

<details><summary markdown="span">MUIGDIPlusRotateCenterImage</summary>

*Description*: 

*Parameters*: hImage, fAngle</details>

<details><summary markdown="span">MUIGDIPlusPaintFill</summary>

*Description*: 

*Parameters*: pGraphics, lpFillGdipRect, dwFillColor</details>

<details><summary markdown="span">MUIGDIPlusPaintFillI</summary>

*Description*: 

*Parameters*: pGraphics, lpFillRectI, dwFillColor</details>

<details><summary markdown="span">MUIGDIPlusPaintFrame</summary>

*Description*: 

*Parameters*: pGraphics, lpFrameGdipRect, dwFrameColor, dwFrameStyle</details>

<details><summary markdown="span">MUIGDIPlusPaintFrameI</summary>

*Description*: 

*Parameters*: pGraphics, lpFrameRectI, dwFrameColor, dwFrameStyle</details>

<details><summary markdown="span">MUILoadPngFromResource</summary>

*Description*: 

*Parameters*: hWin, dwInstanceProperty, dwProperty, idPngRes</details>

<details><summary markdown="span">MUIGDIPlusRectToGdipRect</summary>

*Description*: 

*Parameters*: lpRect, lpGdipRect</details>


### ModernUI Painting And Color Functions

<details><summary markdown="span">MUIPaintBackground</summary>

*Description*: Paints the background color of a dialog or window a specified RGB color and also a border for the window in a specified RGB color. The `MUI_RGBCOLOR` macro is provided for ease of use.

*Parameters*: `hDialogWindow`, `dwBackColor`, `dwBorderColor`</details>

<details><summary markdown="span">MUIPaintBackgroundImage</summary>

*Description*: Similar to `MUIPaintBackground` function, but allows painting of an image as well and specifies the location of the image with the `dwImageLocation` parameter, values can be one of the following: `MUIIL_CENTER`, `MUIIL_BOTTOMLEFT`, `MUIIL_BOTTOMRIGHT`, `MUIIL_TOPLEFT`, `MUIIL_TOPRIGHT`, `MUIIL_TOPCENTER`, or `MUIIL_BOTTOMCENTER`. Image types can be one of the following values: `MUIIT_NONE`, `MUIIT_BMP`,`MUIIT_ICO`, or `MUIIT_PNG`. 

*Parameters*: `hDialogWindow`, `dwBackColor`, `dwBorderColor`, `hImage`, `dwImageType`, `dwImageLocation`</details>

<details><summary markdown="span">MUIGetParentBackgroundColor</summary>

*Description*: Retrieves the background color of the parent window and returns the value in `eax` as an RGB value. Useful for other controls to default to a particular color based on parents background color.

*Parameters*: `hControl`</details>

<details><summary markdown="span">MUIGetParentBackgroundBitmap</summary>

*Description*: Attemps to retrieve the background, as a bitmap (returns `hBitmap` in `eax`), of the parent control, relative to the child control. Useful for faking transparency effects in the child control.

*Parameters*: `hControl`</details>


### ModernUI Window/Dialog Functions

<details><summary markdown="span">MUIApplyToDialog</summary>

*Description*: Applies the ModernUI style to a dialogbox, which is a borderless window and removes the titlebar, system box, min, max, resore and exit buttons. Setting a modern looking caption and min, max, restore and exit buttons and can be achieved with the `ModernUI_CaptionBar` control. dwDropbShadow and dwClipping are parameters for enabling/disabling drop shadows and/or clipping by passing `TRUE` or `FALSE`.

*Parameters*: `hDialogWindow`, `dwDropShadow`, `dwClipping`</details>

<details><summary markdown="span">MUICenterWindow</summary>

*Description*: Centers a window relative to another window's position.

*Parameters*: `hWndChild`, `hWndParent`</details>

<details><summary markdown="span">MUIGetParentRelativeWindowRect</summary>

*Description*: 

*Parameters*: </details>


### ModernUI Region Functions

<details><summary markdown="span">MUILoadRegionFromResource</summary>

*Description*: Loads a GDI region that is stored as `RC_DATA` in a resource. On return the variables pointed to by the`lpRegion`,  and `lpdwSizeRegion` parameters will contain the pointer to the region and the size of the region. The region can be used to make custom window shapes for controls or dialog windows.

*Parameters*: `hInstance`, `idRgnRes`, `lpRegion`, `lpdwSizeRegion`</details>

<details><summary markdown="span">MUISetRegionFromResource</summary>

*Description*: Loads a region from a resource (similar to the `MUILoadRegionFromResource` function) and sets the region to the window specified by the `hWin` parameter. Additionally creates a copy of the region and returns this to the variable pointed to by the `lpdwCopyRgn` parameter - for use with drawing frame borders for example.

*Parameters*: `hWin`, `idRgnRes`, `lpdwCopyRgn`, `bRedraw`</details>


### ModernUI Font Functions

<details><summary markdown="span">MUIPointSizeToLogicalUnit</summary>

*Description*: Converts point sizes to logical units. Typically used for converting font sizes to logical units.

*Parameters*:; `hControl`, `dwPointSize`</details>


### ModernUI Image Functions

<details><summary markdown="span">MUIGetImageSize</summary>

*Description*: Gets the image size of the specified image, based on the specified type: icon, bitmap or png. Width and Height are returned into the variables pointed to by the `lpdwImageWidth` and `lpdwImageHeight` parameters if successful.

*Parameters*: `hImage`, `dwImageType`, `lpdwImageWidth`, `lpdwImageHeight`</details>

<details><summary markdown="span">MUIGetImageSizeEx</summary>

*Description*: 

*Parameters*: </details>

<details><summary markdown="span">MUICreateIconFromMemory</summary>

*Description*: Create an icon from data stored in memory. Typically defined in the `.data` section as a variable with a sequence of binary data. Use `bin2dbex` from masm32 package to generate the byte sequence required.

*Parameters*: `pIconData`, `iIcon`</details>

<details><summary markdown="span">MUICreateCursorFromMemory</summary>

*Description*: 

*Parameters*: </details>

<details><summary markdown="span">MUICreateBitmapFromMemory</summary>

*Description*: 

*Parameters*: </details>

<details><summary markdown="span">MUILoadBitmapFromResource</summary>

*Description*: 

*Parameters*: </details>

<details><summary markdown="span">MUILoadIconFromResource</summary>

*Description*: 

*Parameters*: </details>

<details><summary markdown="span">MUILoadImageFromResource</summary>

*Description*: 

*Parameters*: </details>


### ModernUI DPI Functions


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
