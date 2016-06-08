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


*(to be continued...)*

[Back to Home](https://github.com/Petewg/harbour-core/wiki)     