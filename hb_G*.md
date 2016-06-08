[Back To Home](https://github.com/Petewg/harbour-core/wiki)    
* **hb_gcAll() -> NIL**        
check all memory blocks if they can be released. (further documentation is needed..)

* **hb_GetEnv(`<cEnvVar>, [<cDefaultValue>]`) -> cValue**        
retruns the value of the `<cEnvVar>` environment variable or `<cDefaultValue>` or an empty string if `<cEnvVar>` does not exist and no `<cDefaultValue>` specified.

* **hb_GetFileCount(`<cZipFile>`) -> nFiles**        
return number of files in `<cZipFile>` or `0` (zero) on error (e.g.: when `<cZipFile>` cannot be opened et.c).

* **hb_GetFilesInZip(`<cZipFile>, [<lVerbose>]`) -> aFiles**        
return array with filenames in `<cZipFile>`. If `<lVerbose>`=.T. then each element of array returned is a (sub)array with elements: `{ cFileName, nSize, nMethod, nCompSize, nRatio, dDate, cTime, hb_NumToHex( nCRC, 8 ), nInternalAttr /* cAttr */, lCrypted, cComment }`

* **hb_GetPID(`<cExeFile>`) -> nID** 
returns integer which is the Process ID of running `<cExeFile>`.

* **hb_GetProcess(`<cExeFile>, [@nProcessID]`) -> lSuccess
checks if a process `<cExeFile>` exists (i.e. if cExeFile is running) and optionally stores process ID to `@nProcessID` if passed by reference.

* **hb_GetZipComment(`<zipFileName>`) -> cComment**        
returns the global comment stored within a zip file.

* **hb_GtInfo(`<nInfo>, [<xParam1>], [<xParam2>]`) -> xResult**        
returns and/or change many of GT driver settings. This is a sophisticated function with a plethora of accepted values / performed actions. For a quite long list of GTI_* actions, refer to `/harbour/include/gtinfo.ch` header file.       
*In any case, [take a look at this excellent page](https://github.com/zgamero/sandbox/wiki/HB_GT_INFO "GTI_INFO documentation by Juan Luis Gamero")* to get detailed documentation. Just note that not all settings are supported by all GT drivers.

* **hb_GtVersion() -> cGtID**       
returns GT identifier, e.g.: `WVT`

* **hb_gzClearErr(`<pGZipStream>`) -> NIL**       

* **hb_gzClose(`<pGZipStream>`) -> nResult**       

* **hb_gzCompress(`<cData>, [<nDstBufLen>|<@cBuffer>], [<@nResult>], [<nLevel>] ) -> cCompressedData|NIL**     
compress `cData`. returns compressed data or NIL on Error.

* **hb_gzCompressBound(`<cData>|<nDataLen>`) -> nMaxCompressLen**     

* **hb_gzDirect(`pGZipStream`) -> lResult**      

* **hb_gzDOpen(`<hFile>, <cMode>`) -> pGZipStream**     
returns pointer to `<hFile>` or NIL on Error.

* **hb_gzEof(`<pGZipStream>`) -> lResult**    

* **hb_gzError(`<pGZipStream>, [<@nError>]`) -> cError**     

* **hb_gzFlush(`<pGZipStream>, [<nFlush>]` ) -> nResult**      

* **hb_gzGetC(`<pGZipStream>`) -> nByte**     

* **hb_gzGetS(`<pGZipStream>, <nMaxBytes>`) -> cLine or NIL on error**     

* **hb_gzOpen(`<cFile>, <cMode>`) -> pGZipStream or NIL on Error**       

* **hb_gzPutC(`<pGZipStream>, <nByte>`) -> nResult**        

* **hb_gzPutS(`<pGZipStream>, <cData>`) -> nResult**        

* **hb_gzRead(`<pGZipStream>, <@cData>, [<nLen>]`) -> nResult**       

* **hb_gzRewind(`<pGZipStream>`) -> nResult**        

* **hb_gzSeek(`<pGZipStream>, <nOffset>, [<nWhence>]`) -> nOffset**           

* **hb_gzSetParams(`<pGZipStream>, <nLevel>, <nStrategy>`) -> nResult**           

* **hb_gzTell(`<pGZipStream>`) -> nResult**         

* **hb_gzUnGetC(`<nByte>, <pGZipStream>`) -> nByte**         

* **hb_gzWrite(`<pGZipStream>, <cData>, [<nLen>]`) -> nResult**           

[Back To Home](https://github.com/Petewg/harbour-core/wiki)    