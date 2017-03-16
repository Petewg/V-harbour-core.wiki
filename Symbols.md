Back To [[APIs]]   

### Dynamic symbol table management

Harbour maintains a dynamic symbol table which can store up to **65535** symbols.
Each *non static* function, object message, alias, field, private and public name 
allocates one item in symbol table.   
_The same names share one symbol._   
Below, there are the available functions that help to get several info regarding the dynamic symbol table.   

---

* **__dynsCount()→ nSymbols**     
How much symbols do we have declared in application? 

* **__dynsGetIndex( cSymbol ) → ndsIndex**     
index number of cSymbol

* **__dynsGetName( ndsIndex ) → cName**     
Get name of symbol

* **__dynsIsFun( cSymbol|ndsIndex) → lIs**     
returns .T. if a symbol has a function/procedure pointer, given its name.

* **__dynsGetPRF( ndsIndex) → aInfo**     
profiler: It returns an array with a function or procedure called and consumed times { nTimes, nTime }, given the dynamic symbol index.

* **__dynsN2Ptr( cSymbol ) → pSymbol**     
name to pointer conversion

* **__dynsN2Sym( cSymbol ) → sSymbol**     
name to symbol

* **__dynsP2Name( pSymbol ) → cName**     
pointer to name

* **__dynsVerify() → nResult**     
internal function used to debug dynamic symbol integrity. Returns `0`=Ok, `< 0`=Problem?

[In a message in Harbour users group](https://groups.google.com/forum/#!msg/harbour-users/Vv1cWVqwhtE/OuQo6IxxBQAJ), Przemek wrote the bellow comment and code:
> In normal applications 65535 is reasonable limit,   
any how if someone wants to exploit it then it can always    
do that regardless of the limit, i.e. using code like:
```Harbour_code
   proc main()
      local i := 0, v
      while .t.
         v := "var" + ltrim( str( ++i ) )
         private &v
      enddo
   return
```


Back To [[APIs]]   