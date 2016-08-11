Back To [[Contribs]]

* **win_bitmapIsSupported(`<hDC>, <cBMPbuffer>`) -> nRetval**    
    returns `0` if supported, `< 0` otherwise.

* **win_bitmapType(`<cBMPbuffer>`) -> nType**      
    returned values: `1=BMP, 2=JPEG, 3=PNG, 0=UNKNOWN`.

* **win_DrawBitmap(`<hDC>, <cBMPbuffer>, nLeft, nTop, nRight, nBottom, nWidth, nHeight`) -> lSuccess**   
   *(further documentation/syntax verification(?) is needed..)*

* **win_GetCommandLineParam() -> cParams**   
returns a string with command line parameters that have been passed upon program startup or empty string if no params passed.

* **win_GetOpenFileName(`[[@]<nFlags>], [<cTitle>], [<cInitDir>], [<cDefExt>], [<acFilter>], [[@]<nFilterIndex>], [<nBufferSize>], [<cDefName>]`) -> cFilePath | cPath + e"\0" + cFile1 [ + e"\0" + cFileN ] | ""**    
opening file dialog, returns *cFullPathFilename* if only one file selected, or a <u>**cList**</u> of items delimited by a null char `Chr(0)` containing the FilePath (first item) and the filenames (following items without path), if more than one file selected, or *empty* string if no file selected (e.g. when dialog canceled by user).

* **win_GetSaveFileName(`[[@]<nFlags>], [<cTitle>], [<cInitDir>], [<cDefExt>], [<acFilter>], [[@]<nFilterIndex>], [<nBufferSize>], [<cDefName>]`) -> cFilePath | cPath + e"\0" + <cFile1> [ + e"\0" + cFileN ] | ""**    
saving file dialog, returns same value(s) as the above *win_GetOpenFileName()* function.

* **wapi_GetLongPathName( `<cShortPath>, [@cLongPath] [, nLengthLimit]` ) -> nLongLength**      
   Converts the specified `<cShortPath>` path to its long form.   
   
* **wapi_GetShortPathName( `<cLongPath>, [@cShortPath] [, nLengthLimit]` ) -> nShortLenght**     
   Retrieves the short path form of the specified `<cLongPath>` path.

