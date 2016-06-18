###Harbour Socket API

[Back To Home](https://github.com/Petewg/harbour-core/wiki)              

TODO: Add brief descriptions. (little to nothing docs have been found so far - *help is needed...*)
* **hb_socketGetError() -> nSocketError**

* **hb_socketGetError() -> nSocketError**

* **hb_socketGetOsError() -> nOSError**

* **hb_socketErrorString(`[nSocketErrror = hb_socketGetError()]`) -> cError**

* **hb_socketGetSockName( `hSocket` ) -> aAddr | NIL**

* **hb_socketGetPeerName( `hSocket` ) -> aAddr | NIL**

* **hb_socketOpen( `[nDomain = HB_SOCKET_PF_INET], [nType = HB_SOCKET_PT_STREAM], [nProtocol = 0]` ) -> hSocket**

* **hb_socketClose( `hSocket` ) -> nSuccess**

* **hb_socketsShutdown( `hSocket, [nMode = HB_SOCKET_SHUT_RDWR]` ) -> nSuccess**

* **hb_socketBind( `hSocket, aAddr` ) -> nSuccess**

* **hb_socketListen( `hSocket, [iQueueLen = 10]` ) -> nSuccess**

* **hb_socketAccept( `hSocket, [@aAddr], [nTimeout = FOREVER]` ) -> nSuccess**

* **hb_socketConnect( `hSocket, aAddr, [nTimeout = FOREVER]` ) -> nSuccess**

* **hb_socketSend( `hSocket, cBuffer, [nLen = LEN( cBuffer )], [nFlags = 0], [nTimeout = FOREVER]` ) -> nBytesSent**

* **hb_socketSendTo( `hSocket, cBuffer, [nLen = LEN( cBuffer )], [nFlags = 0], aAddr, [nTimeout = FOREVER]` ) -> nBytesSent**

* **hb_socketRecv( `hSocket, @cBuffer, [nLen = LEN( cBuffer )], [nFlags = 0], [nTimeout = FOREVER]` ) -> nBytesRecv**

* **hb_socketRecvFrom( `hSocket, @cBuffer, [nLen = LEN( cBuffer )], [nFlags = 0], @aAddr, [nTimeout = FOREVER]` ) -> nBytesRecv**

* **hb_socketSetBlockingIO( `hSocket, lValue` ) -> nSuccess**

* **hb_socketSetNoDelay( `hSocket, lValue` ) -> nSuccess**

* **hb_socketSetReuseAddr( `hSocket, lValue` ) -> nSuccess**

* **hb_socketSetKeepAlive( `hSocket, lValue` ) -> nSuccess**

* **hb_socketSetBroadCast( `hSocket, lValue` ) -> nSuccess**

* **hb_socketSetSndBufSize( `hSocket, nValue` ) -> nSuccess**

* **hb_socketSetRcvBufSize( `hSocket, nValue` ) -> nSuccess**

* **hb_socketGetSndBufSize( `hSocket, @nValue` ) -> nSuccess**

* **hb_socketGetRcvBufSize( `hSocket, @nValue` ) -> nSuccess**

* **hb_socketSetMulticast( `hSocket, cAddr` ) -> nSuccess**

* **hb_socketSelectRead( `hSocket, [nTimeout = FOREVER]` ) -> nRet**

* **hb_socketSelectWrite( `hSocket, [nTimeout = FOREVER]` ) -> nRet**

* **hb_socketSelectWriteEx( `hSocket, [nTimeout = FOREVER]` ) -> nRet**

* **hb_socketSelect( `aRead, lSetRead, aWrite, lSetWrite, aExcep, lSetExcep, [nTimeout = FOREVER]` ) -> nRet**

* **hb_socketResolveInetAddr( `cAddr, nPort` ) -> aAddr | NIL**

* **hb_socketResolveAddr( `cAddr, [nFamily = HB_SOCKET_AF_INET]` ) -> cResolved**

* **hb_socketGetHosts( `cAddr, [nFamily = HB_SOCKET_AF_INET]` ) -> aHosts**

* **hb_socketGetIFaces( `[nFamily], [lNoAliases]` ) -> aIfaces**        

[Back To Home](https://github.com/Petewg/harbour-core/wiki)              