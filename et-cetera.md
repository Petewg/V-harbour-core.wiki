[[Home]]

### Dynamicaly created #defines
Harbour creates some #defines which hold special internal information about code being executed et so.
These #defines can then accessed from inside user code by their literal <s>definitions</s> identifiers.   
Some of the most common of them are:


**\__FILE__** and **\__LINE__**    
The full pathname of compiled source file as well as the line *being executed*.     
f.e.: `? __FILE__ , __LINE__` --> `C:\dev\myapp\main.prg      32`      
(can be particularly useful f.e. in debugging)
(*see also: ProcName() & ProcLine() functions*)

**\__DATE__** and  **\__TIME__**      
they hold the date and time when the executable created in the form: `YYYYMMDD` and `HH:MM:SS` respectively.       
f.e.: `? __DATE__ , __TIME__` -->  `20160824 12:27:30`    
(potentially useful f.e. in application versioning). 

**\__HARBOUR__**  
holds the <q>decimal</q> representation of the hexadecimal harbour version. (Three bytes: Major + Minor + Release). For example:    
`? __HARBOUR__` --> `197120`      
for `harbour 3.2` it will return `197120` which is `0x030200` in Hexadecimal notation,       
"translated" to: MajorVersion =`03` MinorVersion =`02` Release =`00`      
whereas for `harbour 3.4` (Viktor's fork) it will be: `197632` or `0x030400` in Hexadecimal.     
(*see also hb_Version() & Version() functions*)

------
[[Home]]