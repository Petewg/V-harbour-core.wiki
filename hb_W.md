[Back to Home](https://github.com/Petewg/harbour-core/wiki)     

* **hb_WAEval( `<pBlock>` ) -> NIL**     
evaluates given `<pBlock>` in each used worakrea.

* **hb_WildMatch( `cPattern, cValue [, lExact]` ) -> lMatch**     
compares `cValue` with `cPattern`. `cPattern` may contain wildcard characters (`?*`). When `lExact` is TRUE then it will check if whole `cValue` is covered by `cPattern` else it will check if `cPattern` is a prefix of `cValue`

* **hb_WildMatchI(...) -> lMatch**       
same as above 'hb_WildMatch()' but case insensitive.

[Back to Home](https://github.com/Petewg/harbour-core/wiki)     
