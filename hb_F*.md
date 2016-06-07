[Back To Home](https://github.com/Petewg/harbour-core/wiki)              
* **hb_FCommit(`<hFileHandle>`) -> NIL**         
Flushes the buffers and causes all buffered data to be written to an opened file.

* **hb_FCopy(`<cSourceFile>, <cDestinationFile>`) -> nSuccess**         
returns 0 on success, nFError on failure.

* **hb_FCreate(`<cFile>, <nCreateFlags>, <nOpenFlags>`) -> nHandle**        
attempts to create `cFile`. retunrs handle to created file on success or nF_Error on failure.

* **hb_FEof(`<nHandle>`) -> lEof**            
returns .T. if the end of file (EOF) has been reached, otherwise .F.

* **hb_FGetAttr(`<cFileName>, @<nAttr>`) -> lSuccess**      
retrieves attributes of a file.

* **hb_FGetDateTime(`<cFileName>, @<tTimeStamp> [, @<cTime>]`) -> lSuccess**         
it stores date/time of `<cFileName>` in `@<DateTimeStamp>` (type="T"). If a 3rd parameter passed then the 2nd will store the date (type="D") and the 3rd the time (type="C") of file.

* **hb_FieldDec(`<cFieldName>|<nFieldPos>`) -> nDecimals**         
returns the number of decimal places of `<cFieldName>` or 0 for non-existent/empty `<cFieldName>`

* **hb_FieldLen(`<cFieldName>|<nFieldPos>`) -> nLen**          
returns the length of `<cFieldName>` or 0 for non-existent/empty `<cFieldName>`.

* **hb_FieldType(`<cFieldName>|<nFieldPos>`) -> cType**       
returns a single character indicating the data type of the specified field, or a null string `""` for non-existent/empty `<cFieldName>`.

* **hb_FileDelete(`<cFileMask> [,<cAttr>]`) -> lResult**        
removes files which match given `<cFileMask>` (it may contain path) and returns `.T.` if at least one file was deleted. Optional `<cAttr>` parameter can be used to include system `"S"` and hidden `"H"` files. If `<cAttr>` contains `"R"` letter then before deleting READONLY attribute is removed.

* **hb_FileExists(`<cFileName>`) -> lExists**        
Checks if `cFileName` exists. Wildcards NOT supported. DOES recognize hidden and/or system files. If `<cFileName>` does not include a path, then it searches ONLY into current working directory (i.e. ignores any `SET DEFAULT` and `SET PATH` setting).

* **hb_FileMatch(`cFile, cPattern`) -> lMatch**           
(further documentation is pending..)

* **hb_FLock(`<nHandle>, <nOffset>, <nBytes> [, <nType ]`) -> lSuccess**         
Locks part or all of any file.

* **hb_FNameDir(`<cFileName>`) -> cDir**        

* **hb_FNameExists(`<cFileName>`) -> lExists**          

* **hb_FNameExt(`<cFileName>`) -> cExt**     

* **hb_FNameExtSet(`<cFileName>, <cExt>`) -> cFileName**        

* **hb_FNameExtSetDef(`<cFileName>, <cDefExt>`) -> cFileName**           

* **hb_FNameMerge(`<cPath>, <cFileName>, <cFileExtension>`) -> cMergedName**         

* **hb_FNameName(`<cFileName>`) -> cName**           

* **hb_FNameNameExt(`<cFileName>`) -> cNameExt**          

* **hb_FNameSplit(`<cFile>, [@cFullDirWithDrive], [@cName], [@cExt], [@cDriveLetter]`) -> NIL**           

* **hb_ForNext(`nStart, nEnd|bEnd, bCode [, nStep ]`) -> NIL**        
a C-like `for()` function.  `bCode` receives the `nIndex` of the For...Next loop as a parameter. e.g.: { |nIndex| ...code... }

hb_FReadLen( <nFHandle>, <nBytesToRead> ) -> cBytesRead - returns a string whith lenght equal or less than <nBytesToRead> or null string if invalid params have been passed.
hb_FSetAttr( <cFileName>, <nAttr> ) -> <lSuccess>
hb_FSetDateTime( <cFileName>, [<dDate>], [<cTime HH;MM;SS>] ) -> <lSuccess> - apply a new date/time to <cFileName>. If invalid date passed, the current system date/time will be used/set
hb_FSize( <cFileName> ) -> nBytes -  returns the size of <cFileName> in bytes.
hb_FTempCreate( [<cTempDir>], [<cPrefix>], [<nFileAttr>], [@<cFileName>] ) -> nFileHandle - Creates and opens a temporary file. The file name of the newly created file is unique with a default ".tmp" extension. To obtain the file name of the temporary file, parameter <cFileName> must be passed by reference and it can be used to remove the temporary file from disk when it is no longer needed.
hb_FTempCreateEx( [@<cFileName>], [<cTempDir>], [<cPrefix>], [<cExtension>], [<nFileAttr>] ) -> nFileHandle - similar to 'hb_FTempCreate()'. Main differences are: added the <cExtension> parameter, so no default ".tmp" extension, and convenient alteration of position of arguments. NOTE: extension separator (i.e.: ".") is not added by default, so it must be included in the beginning of <cExtension> when passed, e.g.: ".temp", otherwise it will be concatenated with filename.
hb_FUnlock( <nHandle>, <nOffset>, <nBytes> ) -> <lSuccess>  (Unlocks part or all of any file)