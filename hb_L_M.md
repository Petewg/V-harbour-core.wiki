[Back to Home](https://github.com/Petewg/harbour-core/wiki)    
* **hb_langErrMsg(` <nErrorCode> `) -> cErrorMessage**      
return the error message associated with an error code using the current language selected. `<nErrorCode>` is one of the generic error codes (EG_...) defined in error.ch

* **hb_langMessage(` <nMsg>[, <cLangID>] `) -> cMessage**     
returns the (international) text associated with the code `<nMsg>`. Parameter `<cLangID>` is an optional language module ID; if not specified the currently selected language module is used. It is similar to `NationMsg()` but gives access to the  whole list of language messages: Day and month names, generic error messages, internal errors, and others...

* **hb_langName(` [<cLangID>] `) -> cLangName**       
returns the name of the language module in use or specified.

* **hb_langNew(` <cNewLangId>, <cNewLangCpId>, <cLangId>, <cLangCpId> `) -> lOK** 
dynamically creates new lang module, translating an existing one then registers it. (for usage example, see Harbour's ChangeLog.txt).

* **hb_langSelect(` [<cNewLang>][, <cCodepage>] `) -> cOldLang**      
sets `<cNewLang>` as default language module for national messages like date/month names, internal warnings and errors, etc. Before calling the function, the language module `<cNewLang>` must have been REQUESTed (e.g.: REQUEST HB_LANG_PT , for Portuguese), otherwise RTE occurs. `<cCodepage>`  is the optional code-page ID into which the language module strings will be automatically converted (encoded) by Harbour. Returns the previous used language ID.    

--------------------------------------------

* **hb_LeftEq(` <cString>, <cSubString> `) -> lEqual**    
 returns .T. when all characters (with the given order) of `<cSubString>` matching to leftmost (same length) part of `<cString>`. Basicaly it's equivalent to: `( Left( <cString1>, Len( <cString2> ) ) == <cString2> )`, but faster and shorter. Can be used f.e. to check if `<cString>` *begins with* `<cSubString>`.  **NOTE: Case sensitive!**

* **hb_LeftEqI(` <cString>, <cSubString> `) -> lEqual**      
returns .T. when all characters (with the given order) of `<cSubString>` matching to leftmost (same length) part of `<cString>`. Same as 'hb_LeftEq()' but **case insensitive!**

-------
* **hb_MemoRead(` <cFile> `) -> cString**      
is identical to MemoRead() except it won't truncate the last byte (on non-UNIX compatible systems) if it's an `EOF` char.

* **hb_MemoWrit(` <cFileName>, <cString>`) -> lSuccess**      
writes (or save) a memo field or character string to a text file on disk. If not specified a path, `<cFileName>` is written to the current directory (ignores SET DEFAULT). If `<cFileName>` already exists, it is overwritten. 
Returns `.T.` on success or `.F.` on failure.   
*NOTE: unlike MemoWrit(), this function* **never** *adds an EOF `Chr( 26 )` character at the end of the created file.*


* **hb_Minute(` <tTimeStamp> `) -> nMinute**    
 returns the minute (mm) part (or "member") of a tTimeStamp.

* **hb_MLEval(`<cString>, <bCode>, [<nLineLength>], [<nTabSize>], [<lWrap>], [<nPos>], [@<nRow>], [@<nCol>]`) -> nLines**      
formats texts using rules like in Cl\*pper MemoEdit() not Cl\*pper memo lines functions. For each processed line `<bCode>` is executed with 2 parameters: `<cLine>` and `<lSoftCR>`. It recognizes and accepts any `EOL`s just like `hb_ATokens( <cText>, .T. )` and strips or converts soft `CR`s depending on word wrap mode.      
*Note: default values for optional parameters are: nLineLength=79, nTabSize=4, lWrap=.T.*

* **hb_MSecToT(` <nMilliseconds> `) -> tTime**       
converts milliseconds to tTimestamp value.

* **hb_mvRestore(` <cFileName>, [lAdditive], [cMask], [lIncludeMask] `) -> xValue**     
restores saved memory variables (public, privates). Returns: 1st restored value or NIL if no value restored or .F. on error.

* **hb_mvSave(` <cFileName>, [cMask] [, lIncludeMask] `) -> NIL**      
saves memory variables (public, privates), visible within the current procedure or user-defined function, to a memory file (`.hbv`). *Supports variable names lengthier than 10 chars.*

[Back to Home](https://github.com/Petewg/harbour-core/wiki)    