### Multi threading
*for a quite detailed reference about Harbour multi thread programming, see* <u>[Alexander's Kresin pages.](http://www.kresin.ru/en/hrbfaq_3.html#Doc11)</u> Also refer to <u>Harbour/doc/xhb-diff.txt,</u> ---section *MULTI THREAD SUPPORT* and forwards---.       

* **hb_threadStart(`[<nThreadAttrs>], <@sStart()>|<bStart>|<cStart> [, <params,...>]` ) -> pThreadID**    

* **hb_threadSelf() -> pThreadID> | NIL**    

* **hb_threadID(`[<pThreadID>]`) -> nThreadNo**        

* **hb_threadJoin(`<pThreadID> [, @<xRetCode>]`) -> lOK**    

* **hb_threadDetach(`<pThreadID>`) -> lOK**        

* **hb_threadQuitRequest(`<pThreadID>`) -> lOK**      

* **hb_threadTerminateAll() -> NIL**      

* **hb_threadWaitForAll() -> NIL**     

* **hb_threadWait(`<pThreadID>|<apThreadID>, [<nTimeOut>] [, <lAll>]`) -> nThreadNo | nThreadCount | 0**     

* **hb_threadOnce(`@<onceControl> [, <bAction>|<@sAction()>]` ) -> lFirstCall**   

* **hb_threadOnceInit(`@<item>, <value>`) -> lInitialized**       

* **__vmCountThreads(`[@<nStacks>], [@<nThreads>]`) -> nThreads**     

* **hb_mutexCreate() -> pMutex**       

* **hb_mutexLock(`<pMutex> [, <nTimeOut>]`) -> lLocked**      

* **hb_mutexUnlock(`<pMutex>`) -> lOK**       

* **hb_mutexNotify(`<pMutex> [, <xVal>]`) -> NIL**        

* **hb_mutexNotifyAll(`<pMutex> [, <xVal>]`) -> NIL**        

* **hb_mutexSubscribe(`<pMutex>, [<nTimeOut>] [, @<xSubscribed>]` ) -> lSubscribed**        

* **hb_mutexSubscribeNow(`<pMutex>, [<nTimeOut>] [, @<xSubscribed>]`) -> lSubscribed**      

* **hb_mutexEval(`<pMutex>, <bCode>|<@sFunc()> [, <params,...>]` ) -> xCodeResult**       

* **hb_mutexQueueInfo(`<pMutex>, [ @<nWaitersCount>] [, @<nQueueLength>]`) -> .T.**      

* **hb_mtvm() -> lMultiThreadVM**       

