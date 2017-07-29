(under constaruction...)   


***String functions** could be considered those that receive a string argument, as their **main parameter**, and do things (or some kind of whatever processing) with this string. [This is not necessarily their "official" definition, if any; it's just the way I do understand them, as well as, a (simplistic) criterion for they be included in this group].*

---
* **<a name="hb_At"></a>hb_At(`<cSearchFor>, <cIntoString>, [<nStart>], [<nEnd>]`) *➜* nPosition**    
returns a positive numeric value (or zero if nothing found) which is the position into **`<cIntoString>`** where `<cSearchFor>` is found. Searching starts from `<nStart>` (*default=1*) up to `<nEnd>` (*default=Len(cIntoString)*). Note: searching is **case sensitive!**

* **hb_AtI(`<cSearchFor>, <cIntoString>, [<nStart>], [<nEnd>]`) *➜* nPos**     
Same as hb_At() above, but **case-Insensitive**.   

* **<a name="atoken"></a>hb_ATokens(`<cString>, [<cDelimiter>|lEOL], [<lSkipStrings>], [<lDoubleQuoteOnly>]`) *➜* aTokens**      
returns an array filled with all individual tokens of a string, that is, all the separate sub-strings that are delimited by either `<cDelimiter>` or by `EOL` (end of line) if `<lEOL>` has been passed (instead of `<cDelimiter>`) and evaluates to `.T.`   
   - If neither `<cDelimiter>` nor `<lEOL>` specified then as delimiter is used an empty space (default).   
   - If `<lSkipStrings>` is .T. (default=.F.), the quoted sub-strings (if any, inside cString) are not tokenized (i.e. are not searched for `<cDelimiter>`).   
   - If `<lDoubleQuoteOnly>` is .T. only the double quote `"` is considered as a quote sign. This argument is meaningful only when `<lSkipStrings>=.T.`      

   - NOTES:  
     - 1) tokenization is case sensitive, in the (rare) case that `<cDelimiter>` is a letter-character.  
     - 2) The delimiters are removed from tokens.   

   - See also: [more tokenization functions](./hb_T/)
---
:back: [[Functions-by-category]]