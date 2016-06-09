[Back to Home](https://github.com/Petewg/harbour-core/wiki)     

* **hb_Scroll( `nTop, nLeft, nBottom, nRight, cnColor, cFillChar` ) -> NIL**     

* **hb_Sec(`<tTimeStamp>`) -> nSecond**      
returns the second (ss) "member" of a tTimeStamp.

* **hb_SecondsCPU( `[<n>]` ) -> nTime**       
reports how many CPU and/or System seconds have elapsed since the beginning of the program execution. possible values and meaning for `<n>`: 1=user CPU time of the current process,  2=system CPU time behalf of the current process,  3=sum of (1+2) (default value),  11=sum of the user CPU time of the current + child process,  12=sum of the system CPU time of the current + child process,  13=sum of (11+12)

* **hb_SecToT( `<nSeconds>` ) -> tTime**    
converts `<nSeconds>` seconds to tTimestamp value.

* **hb_Serialize(` <xValue>, [<lNumSize>], [<cCdpIN>], [<cCdpOUT>] `) -> cSerialized**      
converts `<xValue>` (can be a complex type like a timestamp or a set of data of different types like an array or object) into a sequence of bytes that can be used in various ways, (e.g.: save to disk, transmit across a network et.c.). It can be rebuilt, later, to its original form using 'hb_Deserialze()'.

* **hb_Deserialize( `<cSerialized>, [<cCdpIN>], [<cCdpOUT>]` ) -> xValue**   
recreates to its original structure and returns a complex value or a set of values, previously serialized by 'hb_Serialize()'.

* **hb_SetBuffer( `[<nWriteBuffer>], [<nExtractBuffer>], [<nReadBuffer>]` ) -> NIL**       
(hbziparc function) sets the size of the internal buffers for write/extract/read operation. If the sizes is smaller than the default, the function will automatically use the default values, (65535/16384/32768). This function be called before any of the compression/decompression

* **hb_SetCodepage()**  - depreciated! use hb_cdpSelect() instead.

* **hb_StoD( `[ <cDate> ]` ) -> dDate**      
converts a string representing a date with the format `YYYYMMDD` to a date value. If no `<cDate>` is supplied, an empty date string will be returned. (counterpart of the standard DtoS() function).

* **hb_StoT( `<cDateTime>` ) -> tTimeStamp**       
converts a datetime string to timestamp value (T).

* **hb_StrClear( `@<cVar>` ) -> lResult**        
safely erases the content of a string variable, replacing every byte of it with `Chr(0)`.

* **hb_StrFormat( `<%cFormat1...%cFormatX>, <nParam1, ..., nParamN>` ) -> cString**        
returns a string with the values of the `nParam1, ..., nParamN` embedded and formatted according to `<%cFormat1...%cFormatX>` [format specifiers.](https://en.wikipedia.org/wiki/Printf_format_string)
It is like the `printf()` function in `C` language, but stripped down to fit the Harbour data types.

* **hb_StrIsUTF8( `<cString>` ) -> .T|.F.**      
 check if a string contains UTF8 characters(?).

* **hb_StrReplace( `<cString>, [<cSource>|<acSource>|<hReplace>, [<cDest>|<acDest>]` ) -> cResult**      
replaces different sub-strings in given string. If 2nd parameter is *string* then each character in `<cString>` which exists in `<cSource>` at `<n>` position is replaced by corresponding character at `<n>` position in `<cDest>` or string from `<acDest>[<n>]`. If 2nd parameter is *array* then each `<cString>` sub-string which exists in <acSource> at `<n>` position is replaced by corresponding character at `<n>` position in `<cDest>` or string from `<acDest>[<n>]`. If `<n>` is longer then LEN() of `<cDest>` or `<acDest>` then given character/sub-string is removed from result.

* **hb_StrShrink( `<cString> [, <nCount>]` ) -> cNewString**        
Shrinks the string by 'eating' `<nCount>` characters from right side of the string. Alike to `Left( cString, Len( cString ) - nCount )`.

* **hb_StrToExp( `<cString> [, <lEscaped>]` ) -> cExpression**         
converts string item to valid expression which can be compiled by macro compiler. String may contain any characters. However, if `<lEscaped>` passed as .T., the string returned will be prefixed by the escape literal 'e' (e.g.: e"String").

* **hb_StrToHex( `<cString> [, <cSeparator> ]` ) -> cHexValues**        
converts a string (or buffer) into a string of it's corresponding hexadecimal values optionally separated by `<cSeparator>`. f.e.: `hb_StrToHex( "harbour", ":" )` => `"68:61:72:62:6F:75:72"` or => `"686172626F7572"` when no `":"` separator given.

* **hb_StrToTS( `<cTimeStamp>` ) -> tTimeStamp**        
converts a string `cTimeStamp` to `tTimeStamp` timestamp value. The `<cTimeStamp>` must have the format: `YYYY-MM-DD [H[H][:M[M][:S[S][.f[f[f[f]]]]]]] [PM|AM]` or `YYYY-MM-DDT[H[H][:M[M][:S[S][.f[f[f[f]]]]]]] [PM|AM]`. See also the  inverse 'hb_TSToStr()' function.

* **hb_strToUTF8( `<cStr> [, <cCPID> ]` ) -> cUTF8Str**     
converts ("translate") `<cStr>` to UTF-8. It's similar to 'hb_Translate( cStr, cFromCPID, cToCPID )'.
`<cCPID>` is Harbour codepage id, f.e.: "EN", "ES", "ESWIN" in which `<cStr>` is currently encoded and will be used as basis for translation and if not given then default HVM codepage (set by hb_cdpSelect()) is used.

* **hb_StrXor( `<cString>, <cnBytes>` ) -> cResult**      
Performs a XOR operation in each character of `<cString>` with the string or number supplied in `<cnBytes>`.

NOTE: there exist (in harbour-core library) a hb_socket* family of functions. They will be inserted in a separate doc. page. (TODO).

----
* **hb_TokenCount( `<cString> [, <cDelim>, <lSkipStrings>, <lDoubleQuoteOnly> ]` ) -> nTokens**       
returns the number of tokens in the string. See hb_Atokens().

* **hb_TokenGet( `<cString>, <nToken> [, <cDelim>, <lSkipStrings>, <lDoubleQuoteOnly>]` ) -> cToken**         
returns the <nToken>'th token in the string.

* **hb_TokenPtr( `<cString>, [@]<nPos> [, <cDelim>, <lSkipStrings>, <lDoubleQuoteOnly>]` ) -> cToken**        
returns the first token found in a string. First, it will search for a token separator starting from `<nPos>` character and will return the following token (or portion of it). It is `0-based`, which means you have to pass `<nPos>=0` to get the 1st token. If `<nPos>` is passed by `@reference`, it will hold the position from which will start the next token.

* **hb_Translate( `<cString>, <cCodePageID_From>, <cCodePageID_To>` ) -> cConvertedString**        
converts a string from one code page to the other. Before invoking the function, you must REQUEST both code page modules needed for conversion.

* **hb_TSToStr( `<tTimeStamp> [, <lPacked>]` ) -> cTimeStamp**          
returns `<cTimeStamp>` with the format `YYYY-MM-DD hh:mm:ss.fff`. If `<lPacked>` is .T. empty elements of the timestamp will be stripped out. 

* **hb_TSToUTC( `[<tLocalTime>]` ) -> tUtcTime**     
converts a local time `tTIMESTAMP` to `UTC` time.

* **hb_TtoC( `<dDate>|<tTimeStamp> [, <cDateFormat>, <cTimeFormat>]` ) -> cTimeStamp**     
converts date or timestamp values to timestamp formatted strings.

* **hb_TtoD( `<dDate>|<tTimeStamp> [, @<nSeconds>|@<cTime>, @<cTimeFormat>]` ) -> dDate**        
extracts date and time information from a `timestamp` or `date` value. It returns the date part as a date value. If `<@nSeconds>` or `@<cTime>` parameter is passed by reference then it obtains either the number of seconds in given day specified by `timestamp` value or the time as time string. If no `<cTimeFormat>` passed, then `_SET_TIMEFORMAT` is used.

* **hb_TtoN( `<dDate>|<tTimeStamp>` ) -> nValue**        
converts a date or timestamp value to numeric value. The integer part of returned `<nValue>` is the date part represented as a `Julian` date value, and the decimal part is the time part represented as milliseconds from midnight.

* **hb_TtoS( `<dDate>|<tTimeStamp>` ) -> cDateTime**      
converts a date or timestamp value to string formated as `YYYYMMDDHHMMSSFFF`.

[Back to Home](https://github.com/Petewg/harbour-core/wiki)     
