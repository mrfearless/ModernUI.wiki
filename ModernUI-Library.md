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

*Description*: Starts double buffering. Used in a `WM_PAINT` event. Place after `BeginPaint` call. `lpHDCBuffer` points to a variable used to store the dc of the double buffer (eg. hdcMem). `lpClientRect` points to a `RECT` structure used to store the client rectangle. `lphBufferBitmap` points to a variable used to store the double buffer bitmap.

*Parameters*: `hWin`, `hdcSource`, `lpHDCBuffer`, `lpClientRect`, `lphBufferBitmap`</details>

<details><summary markdown="span">MUIGDIDoubleBufferFinish</summary>

*Description*: Finishes double buffering and cleans up afterwards. Used in a `WM_PAINT` event. Place before `EndPaint` call and after all Blt calls. `hdcBuffer` is the dc of the double buffer (eg. hdcMem). `hBufferBitmap` is the handle to the double buffer bitmap. `hBitmapUsed`, `hFontUsed`, `hBrushUsed`, and `hPenUsed` are optional parameters. If you have used a bitmap image (not the double buffer bitmap which is hBufferBitmap) or a font, brush or pen in your code in the hdcBuffer you can pass the handles here for cleaning up, otherwise pass 0 for the parameters that you havent used.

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

*Description*: Fills a rectangle with a specific color. `lpFillRect` is a pointer to a `RECT` containing the bounding box to fill. `dwFillColor` is an `RGBCOLOR` to paint fill the rectangle with.

*Parameters*: `hdc`, `lpFillRect`, `dwFillColor`</details>

<details><summary markdown="span">MUIGDIPaintFrame</summary>

*Description*: Draws a border (or parts of) around a rectangle with a specific color. `lpFrameRect` is a pointer to a `RECT` containing the bounding box of the frame. `dwFrameColor` is an `RGBCOLOR` to paint the frame edges. If `dwFrameColor` is -1 then no painting occurs. `dwFrameStyle` indicates what parts of the frame are painted. `dwFrameStyle` can be a combination of the following flags: `MUIPFS_NONE`, `MUIPFS_LEFT`, `MUIPFS_TOP`, `MUIPFS_BOTTOM`, `MUIPFS_RIGHT`, `MUIPFS_ALL`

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

*Parameters*: `hWin`, `pGraphics`, `lpBitmapHandle`, `lpGraphicsBuffer`</details>

<details><summary markdown="span">MUIGDIPlusDoubleBufferFinish</summary>

*Description*: 

*Parameters*: `hWin`, `pGraphics`, `hBitmap`, `pGraphicsBuffer`</details>

<details><summary markdown="span">MUIGDIPlusRotateCenterImage</summary>

*Description*: Rotates an Image around its center. `fAngle` is a `REAL4` value indicating the angle in degrees to rotate the original `hImage` by. Returns a new image handle of the rotated image.

*Parameters*: `hImage`, `fAngle`</details>

<details><summary markdown="span">MUIGDIPlusPaintFill</summary>

*Description*: Fills a rectangle with a specific color. `lpFillRect` is a pointer to a `GDIRECT` containing the bounding box to fill. `dwFillColor` is an `ARGB` color to paint fill the rectangle with (use `MUI_ARGBCOLOR` macro for ease of use in specifying `ARGB` color).

*Parameters*: `pGraphics`, `lpFillGdipRect`, `dwFillColor`</details>

<details><summary markdown="span">MUIGDIPlusPaintFillI</summary>

*Description*: Fills a rectangle with a specific color. `lpFillRectI` is a pointer to a `RECT` containing the bounding box to fill. `dwFillColor` is an `ARGB` color to paint fill the rectangle with.

*Parameters*: `pGraphics`, `lpFillRectI`, `dwFillColor`</details>

<details><summary markdown="span">MUIGDIPlusPaintFrame</summary>

*Description*: Draws a border (or parts of) around a rectangle with a specific color. `lpFrameRect` is a pointer to a `GDIRECT` containing the bounding box of the frame. `dwFrameColor` is an `ARGB` color to paint the frame edges (use `MUI_ARGBCOLOR` macro for ease of use in specifying `ARGB` color). If `dwFrameColor` is -1 then no painting occurs. `dwFrameStyle` indicates what parts of the frame are painted. `dwFrameStyle` can be a combination of the following flags: `MUIPFS_NONE`, `MUIPFS_LEFT`, `MUIPFS_TOP`, `MUIPFS_BOTTOM`, `MUIPFS_RIGHT`, `MUIPFS_ALL`

*Parameters*: `pGraphics`, `lpFrameGdipRect`, `dwFrameColor`, `dwFrameStyle`</details>

<details><summary markdown="span">MUIGDIPlusPaintFrameI</summary>

*Description*: Draws a border (or parts of) around a rectangle with a specific color. `lpFrameRectI` is a pointer to a `RECT` containing the bounding box of the frame. `dwFrameColor` is an `ARGB` color to paint the frame edges. If `dwFrameColor` is -1 then no painting occurs. `dwFrameStyle` indicates what parts of the frame are painted. `dwFrameStyle` can be a combination of the following flags: `MUIPFS_NONE`, `MUIPFS_LEFT`, `MUIPFS_TOP`, `MUIPFS_BOTTOM`, `MUIPFS_RIGHT`, `MUIPFS_ALL`

*Parameters*: `pGraphics`, `lpFrameRectI`, `dwFrameColor`, `dwFrameStyle`</details>

<details><summary markdown="span">MUILoadPngFromResource</summary>

*Description*: 

*Parameters*: `hWin`, `dwInstanceProperty`, `dwProperty`, `idPngRes`</details>

<details><summary markdown="span">MUIGDIPlusRectToGdipRect</summary>

*Description*: Convert a normal `RECT` structure to a `GDIPRECT` structure.

*Parameters*: `lpRect`, `lpGdipRect`</details>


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

*Description*: Get rectangle of a window/control relative to it's parent. `hControl` is the handle to the control to get the relative rectangle for. `lpRectControl` points to a `RECT` structure that will store the result..

*Parameters*: `hControl`, `lpRectControl`</details>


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

*Description*: Similar to `MUIGetImageSize`, but also returns centering x and y co-ord information based on rectangle of `hWin`

*Parameters*: `hWin`, `hImage`, `dwImageType`, `lpdwImageWidth`, `lpdwImageHeight`, `lpdwImageXPos`, `lpdwImageYPos`</details>

<details><summary markdown="span">MUICreateIconFromMemory</summary>

*Description*: Create an icon from data stored in memory. Typically defined in the `.data` section as a variable with a sequence of binary data. Use `bin2dbex` from masm32 package to generate the byte sequence required. `pIconData` is a pointer to the icon file data.

*Parameters*: `pIconData`, `iIcon`</details>

<details><summary markdown="span">MUICreateCursorFromMemory</summary>

*Description*: Creates a cursor from icon/cursor data stored in memory. Typically defined in the `.data` section as a variable with a sequence of binary data. Use `bin2dbex` from masm32 package to generate the byte sequence required.`pCursorData` is a pointer to the cursor file data.

*Parameters*: `pCursorData`</details>

<details><summary markdown="span">MUICreateBitmapFromMemory</summary>

*Description*: Create an bitmap from data stored in memory. Typically defined in the `.data` section as a variable with a sequence of binary data. Use `bin2dbex` from masm32 package to generate the byte sequence required. `pBitmapData` is a pointer to the bitmap file data.

*Parameters*: `pBitmapData`</details>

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
