[Back to Home](https://github.com/Petewg/harbour-core/wiki)    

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

---
* **hb_GetZipComment(`<zipFileName>`) -> cComment**        
returns the global comment stored within a zip file.
* **hb_SetDiskZip( `<bBlock>` ) -> .T.**      
`<bBlock>` is a Code block that will be executed when the need of changing disk are need. It always returns True.

* **hb_unzipClose( `hUnzip` ) -> nError**        

* **hb_unzipExtractCurrentFile( `hUnzip, [ cFileName ], [ cPassword ]` ) -> nError**         

* **hb_unzipExtractCurrentFileToHandle( `hZip, fhnd, [ cPassword ]` ) -> nError**         

* **hb_UnzipFile(`<cZipFile>, <bBlock>, <lWithPath>, <cPassWord>, <cPath>, <cFile>|<nFile>|<acFiles>, <pFileProgress>`) -> lCompress**      
Unzip a compressed file. The <cPath> is a mandatory parameter when `<lWithPath>=.T.`  Set to `".\"` to extract to the current directory. If `<cFile>`, `<nFile>` or `<acFiles>` are not provided, all files will be extracted!    
Hint: use `hb_GetFilesInZip( <cZipFile> )` to get arraylist of files and `hb_DirBuild()` to create destination sub-folders before unziping.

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

* **hb_ZipDeleteFiles( `<cZipFile>, <cFiletoDelete> | <aFiles> | <nFilePos>` ) -> lDeleted**       
deletes file(s) from an zip archive

* **hb_ZipFile(`<cFile>, <cFileToCompress>|<aFiles>, [<nLevel>, <bBlock>, <lOverWrite>, <cPassword>, <lWithPath>, <lWithDrive>, <pFileProgress>]`) -> lCompress**         
creates a zip file. If `<bBlock>` is used, every time the file is opened to compress it will evaluate bBlock. Parameters automatically passed to `bBlock` are `cFile` and `nPos`.

* **hb_ZipFileByPKSpan(`<cFile>, <cFileToCompress>|<aFiles>, [<nLevel>, <bBlock>, <lOverWrite>, <cPassword>, <lWithPath>, <lWithDrive>, <pFileProgress>]`) -> lCompress**       
creates a zip file on removable media. Before calling this function, set an 'Changedisk' codeblock by calling the 'hb_SetDiskZip()'.

* **hb_ZipFileByTDSpan(`<cFile>, <cFileToCompress>|<aFiles>, [<nLevel>, <bBlock>, <lOverWrite>, <cPassword>, <iSize>, <lWithPath>, <lWithDrive>, <pFileProgress>]`) -> lCompress**        
creates a zip file. - retruns .T. if file was created, otherwise .F.

* **hb_zipFileClose( `hZip` ) -> nError**         

* **hb_zipFileCRC32( `cFileName` ) -> nError**       

* **hb_zipFileCreate(`hZip, cZipName, tDateTime, cTime, nInternalAttr, nExternalAttr, [nMethod=HB_ZLIB_METHOD_DEFLATE], [nLevel=HB_ZLIB_COMPRESSION_DEFAULT], [cPassword, ulFileCRC32], [cComment]`) -> nError**        

* **hb_zipFileWrite( `hZip, cData [, nLen ]` ) -> nError**       

* **hb_zipOpen(`cFileName, [ iMode = HB_ZIP_CREATE ], [ @cGlobalComment ]`) -> hZip**        

* **hb_zipStoreFile( `hZip, cFileName, [ cZipName ], [ cPassword ], [ cComment ]` ) -> nError**       

* **hb_zipStoreFileHandle( `hZip, fhnd, cZipName, [ cPassword ], [ cComment ]` ) -> nError**        

* **hb_ZipTestPK( `<cFile>` ) -> nReturnCode**        
checks if the disk inserted is the last disk of an backup set or not. On error it will return: `114=Incorrect Disk` the follow` or `103=No Call back was set with hb_ZipTestPK().`


* **hb_ZLibVersion( `[<nType>]` ) -> <ZlibVersion**        

* **hb_ZUncompress(`<cCompressedData>, [<nDstBufLen>|<@cBuffer>], [<@nResult>]`) -> cUnCompressedData**       
returns uncompressed data or NIL on error.

* **hb_ZUncompressLen( `<cCompressedData>, [<@nResult>]` ) -> nLen**        
returns the length of uncompressed data or `-1` on error.

* **hb_ZCompress(`<cData>, [<nDstBufLen>|<@cBuffer>], [<@nResult>], [<nLevel>]`) -> cCompressedData** 
returns compressed data or NIL on Error.

* **hb_ZCompressBound( `<cData>|<nDataLen>` ) -> nMaxCompressLen**       

* **hb_ZError( `<nError>` ) -> cErrorDescription**    

