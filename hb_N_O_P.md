[Back to Home](https://github.com/Petewg/harbour-core/wiki)    

* **hb_ntoc( `<nValue>` ) -> cValue**     
it converts numeric value to string trying to keep all significant digits in double numbers.      
Returns converted value or `null` string, if the nValue passed is not numeric (or not passed).       
(new function, available after [2016-06-20 commit, revision: 19525](https://github.com/harbour/core/commit/6df7fc613290427f49d24f08fef6836d374e9eb4))

* **hb_ntos(` <nValue> `) -> cSstring**      
converts any numeric value to a string, trimming all the surplus spaces, equivalent to 'LTrim(Str( nNumber ))'.   
Returns converted value or `null` string, if the nValue passed is not numeric (or not passed).     

* **hb_NtoT(` <nValue> `) -> tTimeStamp**      
converts a numeric value `nValue` to a timestamp.

* **hb_NumToHex(` <nDecNumber> [, <nHexDigits> ] `) -> cHexNumber**      
converts a decimal number into a hexadecimal number. You can specify the length of the resulting hexadecimal number with `<nHexDigits>`.

-------
* **hb_osPathDelimiters() -> cPathDelimiters**       
returns `\/:` on windows, `/` on *nixes.

* **hb_OsPathListSeparator() -> PathListSeparator**      
returns the character used as separator in a list of paths. It is semicolon `;` on windows, colon `:` on \*nixes.

* **hb_OsPathSeparator() -> OSpathSepator**     
returns the character used as path separator; usually backslash `\` on Windows, slash `/` on  \*nixes. Deprecated! Use `hb_ps()` instead.

-----
* **hb_PathJoin(`<cPathAbsolute>, <cPathRelative>`) -> cResultPath**    
attempts to, safely, join the given paths to form a unified one.     
If `<cPathRelative>` is not string the returned value is null string `""`    
otherwise,     
*returns:* `<cPathRelative>` when it includes a drive letter or starts with a path delimiter (e.g. `:\/`) or when `<cPathAbsolute>` is empty or not path or not string;       
otherwise,     
*returns:* `<cPathAbsolute>` properly joined with the `<cPathRelelative>` at the end. Both paths should be ending with path-separators, in order to be joined correctly. (to ensure this, use hb_DirSepAdd() if needed).

* **hb_PIsByRef( `<nParam>` ) -> lIsByRef**         
returns .T. if the `nParam` is passed by reference.

* **hb_PRead( `<nPipeHandle>, <@cBuffer>, [<nBytes>], [<nTimeOut>]` ) -> nBytesRead**        
It can be used for unblocking read from pipes, i.e. using handles returned by `hb_processOpen()` function. `<nPipeHandle>` is pipe read handle, `<cBuffer>` is string variable passed by reference with read buffer, `<nBytes>` is maximum number of bytes which can be read, `<nTimeOut>` is timeout in milliseconds to wait for data to read;      
this function returns when at least one byte can be read. Returned `<nBytesRead>` is number of bytes read from the pipe. On error return `-1`.

* **hb_processClose( `<hProcess> , [lGentle]` ) -> lSuccess**        
closes an opened process.

* **hb_processOpen( `<cCommand>, [ @<cStdIn> ], [ @<cStdOut> ], [ @<cStdErr> ], [ <lDetach> ], [@PID]` ) -> hProcess**     

* **hb_ProcessRun( `<cCommand>, [ <cStdIn> ], [ @<cStdOut> ], [ @<cStdErr> ], [ <lDetach> ]` ) -> nResult**        

* **hb_processValue( `<hProcess> , [lWait]` ) -> nStatus**      

* **hb_ProgName() -> cExeName**       
returns the executable program name.

* **hb_ps() -> OSpathSepator**     
returns the character used as path separator; usually backslash `\` on Windows, slash `/` on  \*nixes.

* **hb_PValue( `<nParam> [, <uNewValue> ]` ) -> uValue**       
returns the value passed in the `<nParam>` parameter and optionally assigns a new value to it. It returns the *current* (not the original passed) parameter value.

* **hb_PWrite( `<nPipeHandle>, <cBuffer>, [<nBytes>], [<nTimeOut>]` ) -> nBytesWritten**     

TODO: hb_PathNormalize(), hb_PathRelativize(), hb_PCodeVer()

[Back to Home](https://github.com/Petewg/harbour-core/wiki)    