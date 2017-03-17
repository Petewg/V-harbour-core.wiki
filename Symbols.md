Back To [[Home]]   

### Dynamic symbol table management

Harbour maintains a dynamic symbol table which can store up to **65535** symbols.
Each *non-static* **function, object message, alias, field, private and public** name 
allocates one item in symbol table. _The same names share one symbol._   
Below, are the available functions that help exporting several info, regarding the dynamic symbol table.   
<hr>


* **__dynsCount()→ nSymbols**     
How much symbols have been already allocated/stored in dynamic symbol table? 

* **__dynsGetIndex( `<cSymbol>` ) → ndsIndex**     
returns the ordinal index number of the given `<cSymbol>` into symbol table.

* **__dynsGetName( `ndsIndex` ) → cName**     
returns the name of symbol found in `ndsIndex` position of symbol table.

* **__dynsIsFun( `<cSymbol> | <ndsIndex>`) → TRUE|FALSE**     
returns `.T.` if the given `<cSymbol>` (or the symbol in `<ndsIndex> position) has a function/procedure pointer, otherwise `.F.`. In other words the returned value will be TRUE if `<cSymbol>` is a function/procedure, or it will be FALSE if it's a variable, alias etc.

* **__dynsGetPRF( `<ndsIndex>` ) → aInfo**     
*profiling function:* It returns an array with a structure `{ nTimes, nTime }` where `nTimes` represents the number of  times the function or procedure, found in `<ndsIndex>` position of symbol table, has been called    
and `nTime` represents the total time that has been consumed while executing that function/procedure.

* **__dynsN2Ptr( `<cSymbol>` ) → pSymbol**     
name to pointer conversion. (valtype: `P`)

* **__dynsN2Sym( cSymbol ) → sSymbol**     
name to symbol conversion. (valtype: `S`)

* **__dynsP2Name( pSymbol ) → cName**     
pointer to name conversion. (valtype: `C`)

* **__dynsVerify() → nResult**     
internal function used to debug dynamic symbol integrity. Returns `0`=Ok, `< 0`=Problem?

<hr width="100%" background-color="red" size=2>

[In a message in Harbour users group](https://groups.google.com/forum/#!msg/harbour-users/Vv1cWVqwhtE/OuQo6IxxBQAJ), Przemek wrote the bellow comment and code regarding the size of dynamic symbol table:
> In normal applications 65535 is reasonable limit,   
any how if someone wants to exploit it then it can always    
do that regardless of the limit, i.e. using code like:

```Harbour
   proc main()
      local i := 0, v
      while .t.
         v := "var" + ltrim( str( ++i ) )
         private &v
      enddo
   return
```
<hr width="100%" background-color="red" size=2>

Back To [[Home]]   