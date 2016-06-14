###Harbour Regular Expressions <a name="TopOfPage"></a>
[Back To Home](https://github.com/Petewg/harbour-core/wiki)              

Note: functions found below, is a synoptic list, picked out from [Juan Gamero's site](https://github.com/zgamero/sandbox/wiki/X_RegularExpressions) and is cited here for a quick reference. For an extensive documentation about Harbour Regular Expressions please visit his site (click the above link.)

* **hb_AtX(`<cRegEx>, <cString>, [<lCaseSensitive>], [@<nStart>], [@<nLen>]`) -> cFoundString or NIL**   
Searches within `<cString>` string for a sub-string matching with `<cRegEx>` regular expression.

* **hb_RegExComp( `<cPattern> [, <lCaseSensitive>, <lMultiLine>]` ) -> pCompRegex**     
compiles a regular expression pattern.    
`<cPattern>` is the regular to be compiled.    
`<lCaseSensitive>` specifies whether compiled reg-expression will be case-sensitive or not. (default `.T.`)      
`<lMultiLine>` specifies wheter the compiled reg-expression will use the multi-line mode for matching. (default `.F.`)   
returns `POINTER` to regex-code.

* **hb_IsRegEx( `<uExp>` ) -> <lIsCompRegEx>**        
returns `.T.` if `<uExp>` is a *compiled* regular expression, otherwise `.F.`

* **hb_RegEx(`<hRegEx>|<cRegEx>, <cText> [ , <lCaseSensitive>, <lMultiLine> ]`) -> aMatch**       
1st param is the matching pattern and can be a compiled (`<hRegEx>`) or a raw (`<cRegEx>`) regular expression.    
2nd param `<cText>` is the string that is being scanned for matches.    
returns an array of strings with the first full-match text and it’s corresponding sub-matches texts, if any.    
Structure of the array that is returned: `aMatch := { cFullMatch [, cSubMatch1, ..., cSubMatchN] }`      
If no match found, the returned array will be empty. 

* **hb_RegExAll(`<hRegEx>|<cRegEx>, <cText> [, <lCaseSensitive>, <lMultiline>, <nMaxMatches>, <nGetMatch>, <lOnlyMatch>]`) -> aMatches**       
returns array of arrays with all the matches of the pattern in the string. `<nMaxMatches>` limits the number of matches to be found.        
Structure of the array that is returned: `aMatch := { {cFullMatch1 [, cSubMatch1, ..., cSubMatchN]}, {...} }`       
If no match found, returned array will be empty. (for details about optional params, refer to Juan's relevant page).


[Back to top](#Top)         
[Back To Home](https://github.com/Petewg/harbour-core/wiki)              
