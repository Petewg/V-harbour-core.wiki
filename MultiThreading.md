### Multi threading
*for a quite detailed reference about Harbour multi thread programming, see* <u>[Alexander's Kresin pages.](http://www.kresin.ru/en/hrbfaq_3.html#Doc11)</u> Also refer to <u>Harbour/doc/xhb-diff.txt,</u> ---section *MULTI THREAD SUPPORT* and forwards---.       

* **hb_threadStart(`[<nThreadAttrs>,] <@sStart()>|<bStart>|<cStart> [, <params,...>]` ) -> pThreadID|NIL**     
attempts to create a new thread and start executing the code specified by `<@sStart()>|<bStart>|<cStart>` which can be a function Symbol or a code-Block or a function Name. `<params,...>` is an optional list of parameters passed to the function or code-block. `[<nThreadAttrs>]`, if passed, specifies the attributes of thread, as defined into *hbthread.ch*   
Returns either a `pointer` to the newly created thread or `NIL` on failure. 

* **hb_threadSelf() -> pThreadID> | NIL**  
returns either the `pointer` of thread from which it is the 'hb_threadSelf()' invoked or `NIL` if this pointer happens to be NULL. 

* **hb_threadID(`[<pThreadID>]`) -> nThreadNo**        
returns the numeric ID of the the current or `<pThreadID>` thread into the threads' stack. 

* **hb_threadJoin(`<pThreadID> [, @<xRetCode>]`) -> lOK**    
suspends execution of the current thread, until the thread pointed by `<pThreadID>` ends executing (exit). If `@<xRetCode>` passed (by reference), obtains the exit (?) code of that thread.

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

