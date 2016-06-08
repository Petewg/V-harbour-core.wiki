[Back to Home](https://github.com/Petewg/harbour-core/wiki)     

* **hb_Rand32() -> nRandomInt**      
returns a randomly grabbed integer between `0` and `0xFFFFFFFF` inclusive. - (0xFFFFFFFF = 4.294.967.295)

* **hb_Random( `[<x> [, <y>]]` ) -> nRandomReal**      
returns a real number `<n>` so that: `0 <= n < 1` (if no params passed), or `0 <= n < x` (if `<x>` passed), or `x <= n < y` (if `x,y` passed). Note: value of `<y>` (if any), is NOT included in values returned.

* **hb_RandomInt( `[<x> [, <y>]]` ) -> nRandomInt**      
returns an integer number `<n>` so that: `1 <= n <= x` (when only `x` passed), or `x <= n <= y` (when `x` and `y` passed), or `0s` and `1s` almost evenly distributed (when no params passed). Note: values of `x,y` (if any), are INCLUDED in values returned.

* **hb_RandomIntMax() -> 2147483645** 

* **hb_RandomSeed( <nSeed> ) -> NIL**       
seeds (i.e. initializes) the random number generator used by `hb_Rand*` family functions. Should be invoked once before calling a 'randomizer' function.

* **hb_RandStr( `<n>` ) -> cRandChars**     
returns a string of `<n>` random characters.

* **hb_RAScan( `<aArray>, <uValue> [, <nStart>, <nCount>, <lExact>]` ) -> nPosition**     
scans (right to left) for `<uValue>` into `<aArray>` and returns `<nPosition>` of found or `<zero>` if nothing found.

* **hb_RAt( `<cSearchFor>, <cIntoString>, [<nStart>], [<nEnd>]` ) -> nPosition**       
It finds the last (rightmost) match of `<cSearchFor>` into `<cIntoString>` in the range `<nStart>`-`<nEnd>`. IOW, the search is performed from the right to left.

* **hb_RDDInfo( `<nConstandIndex>, [<xNewSetting>], [<xcRDDName>], [<nConnection>]` ) -> cCurrentRDDInfo**     
returns various useful infos regarding RRD used. (for Info constants see dbinfo.ch)

* **hb_releaseCPU() -> NIL**        
release a CPU time slice. (further documentation/explanation needed..)

* **hb_Run( `<cCommand>` ) -> nErrorLevel**     
returns the exit-code (or OS errorlevel) that results by executing (running) of `<cCommand>`.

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

[Back to Home](https://github.com/Petewg/harbour-core/wiki)     
