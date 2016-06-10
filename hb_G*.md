[Back To Home](https://github.com/Petewg/harbour-core/wiki)    
* **hb_gcAll() -> NIL**        
Scans the memory and releases all garbage memory blocks.

* **hb_GetEnv(`<cEnvVar>, [<cDefaultValue>]`) -> cValue**        
retruns the value of the `<cEnvVar>` environment variable or `<cDefaultValue>` or an empty string if `<cEnvVar>` does not exist and no `<cDefaultValue>` specified.

* **hb_GetFileCount(`<cZipFile>`) -> nFiles**        
return number of files in `<cZipFile>` or `0` (zero) on error (e.g.: when `<cZipFile>` cannot be opened et.c).

* **hb_GetFilesInZip(`<cZipFile>, [<lVerbose>]`) -> aFiles**        
return array with filenames in `<cZipFile>`. If `<lVerbose>`=.T. then each element of array returned is a (sub)array with elements: `{ cFileName, nSize, nMethod, nCompSize, nRatio, dDate, cTime, hb_NumToHex( nCRC, 8 ), nInternalAttr /* cAttr */, lCrypted, cComment }`

* **hb_GetPID(`<cExeFile>`) -> nID** 
returns integer which is the Process ID of running `<cExeFile>`.

* **hb_GetProcess(`<cExeFile>, [@nProcessID]`) -> lSuccess**         
checks if a process `<cExeFile>` exists (i.e. if cExeFile is running) and optionally stores process ID to `@nProcessID` if passed by reference.

* **hb_GtInfo(`<nInfo>, [<xParam1>], [<xParam2>]`) -> xResult**        
returns and/or change many of GT driver settings. This is a sophisticated function with a plethora of accepted values / performed actions. For a quite long list of GTI_* actions, refer to `/harbour/include/gtinfo.ch` header file.       
*In any case, [take a look at this excellent page](https://github.com/zgamero/sandbox/wiki/HB_GT_INFO "GTI_INFO documentation by Juan Luis Gamero")* to get detailed documentation. Just note that not all settings are supported by all GT drivers.

* **hb_GtVersion() -> cGtID**       
returns GT identifier, e.g.: `WVT`

[Back To Home](https://github.com/Petewg/harbour-core/wiki)    