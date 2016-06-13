[Back to Home](https://github.com/Petewg/harbour-core/wiki)    

###Harbour-core Functions

* **hb_gzClearErr(`<pGZipStream>`) -> NIL**       

* **hb_gzClose(`<pGZipStream>`) -> nResult**       

* **hb_gzCompress(`<cData>, [<nDstBufLen>|<@cBuffer>], [<@nResult>], [<nLevel>]` ) -> cCompressedData|NIL**     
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

-----

* **hb_ZLibVersion( `[<nType>]` ) -> <ZlibVersion**        

* **hb_ZUncompress(`<cCompressedData>, [<nDstBufLen>|<@cBuffer>], [<@nResult>]`) -> cUnCompressedData**       
returns uncompressed data or NIL on error.

* **hb_ZUncompressLen( `<cCompressedData>, [<@nResult>]` ) -> nLen**        
returns the length of uncompressed data or `-1` on error.

* **hb_ZCompress(`<cData>, [<nDstBufLen>|<@cBuffer>], [<@nResult>], [<nLevel>]`) -> cCompressedData** 
returns compressed data or NIL on Error.

* **hb_ZCompressBound( `<cData>|<nDataLen>` ) -> nMaxCompressLen**       

* **hb_ZError( `<nError>` ) -> cErrorDescription**    

---
### hbmzip library

* **hb_unzipClose( `hUnzip` ) -> nError**        

* **hb_unzipExtractCurrentFile( `hUnzip, [ cFileName ], [ cPassword ]` ) -> nError**         

* **hb_unzipExtractCurrentFileToHandle( `hZip, fhnd, [ cPassword ]` ) -> nError**         

* **hb_unzipFileClose( `hUnzip` ) -> nError**   

* **hb_unzipFileFirst( `hUnzip` ) -> nError**       

* **hb_unzipFileGoto( `hUnzip, nPosition` ) -> nError**         

* **hb_unzipFileInfo(`hUnzip, @cZipName, @tDateTime, @cTime, @nInternalAttr, @nExternalAttr,  @nMethod, @nSize, @nCompressedSize, @lCrypted, @cComment`) -> nError**           

* **hb_unzipFileNext( `hUnzip` ) -> nError**           

* **hb_unzipFileOpen( `hUnzip, [ cPassword ]` ) -> nError**             

* **hb_unzipFilePos( `hUnzip` ) -> nPosition**         

* **hb_unzipFileRead( `hUnzip, @cBuf [, nLen ]` ) -> nRead**         

* **hb_unzipGlobalInfo( `hUnzip, @nEntries, @cGlobalComment` ) -> nError**          

* **hb_unzipOpen( `cFileName` ) -> hUnzip**        

* **hb_zipClose( `hZip, [ cGlobalComment ]` ) -> nError**     

* **hb_zipDeleteFile( `cZipFile, cFileMask` ) -> nError**          

* **hb_zipFileClose( `hZip` ) -> nError**         

* **hb_zipFileCRC32( `cFileName` ) -> nError**       

* **hb_zipFileCreate(`hZip, cZipName, tDateTime, cTime, nInternalAttr, nExternalAttr, [nMethod=HB_ZLIB_METHOD_DEFLATE], [nLevel=HB_ZLIB_COMPRESSION_DEFAULT], [cPassword, ulFileCRC32], [cComment]`) -> nError**        

* **hb_zipFileWrite( `hZip, cData [, nLen ]` ) -> nError**       

* **hb_zipOpen(`cFileName, [ iMode = HB_ZIP_CREATE ], [ @cGlobalComment ]`) -> hZip**        

* **hb_zipStoreFile( `hZip, cFileName, [ cZipName ], [ cPassword ], [ cComment ]` ) -> nError**       

* **hb_zipStoreFileHandle( `hZip, fhnd, cZipName, [ cPassword ], [ cComment ]` ) -> nError**        

---
### hbziparc library

* **hb_ZipFile(`<cFile>, <cFileToCompress>|<aFiles>, <nLevel>, <bBlock>, <lOverWrite>, <cPassword>, <lWithPath>, <lWithDrive>, <bFileProgress>`) -> lSuccess**       
creates a zip file and returns .T. on success, .F. on failure.    
<u>ARGUMENTS</u>       
`<cFile>` : name of the zip file to create. If the extension is omitted, `.zip` will be assumed.;        
`<cFileToCompress>` or `<aFiles>` : name of a file or array of files to compress (can contain drive and/or path);      
`<nLevel>` : compression level ranging from `0` (less) to `9` (max);         
`<bBlock>` : code block evaluated while compressing. parameters passed to bBlock are `cFile` and `nPos`;      
`<lOverWrite>` : toggle to overwrite (.T.) or not (.F.) the file if exists (default: .T.);           
`<cPassword>` : password to encrypt the files;               
`<lWithPath>` : toggle to store the path or not (default: .F.);        
`<lWithDrive>` : toggle to store the Drive letter and path or not (default: .F.);            
`<bFileProgress>` : code block for each File Progress. parameters passed to block are `nPos` and `nTotal` e.g.: `{|nPos,nTotal| GaugeUpdate( aGauge1, nPos / nTotal ) }`.        
