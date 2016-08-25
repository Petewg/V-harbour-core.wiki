[[Home]]

### Dynamicaly created #defines
Harbour preprocessor recognizes several dynamically created #defines which <q>hold</q> special internal information about code being executed, the compilation environment and such.
These #defines can then used inside user code by their literal <s>definitions</s> identifiers.   
Some of the most common of them are:


**\__FILE__** and **\__LINE__**    
The full pathname of compiled source file as well as the line into that source where the \__LINE__ identifier *is encountered*.     
f.e.: `? __FILE__ , __LINE__` --> `C:\dev\myapp\main.prg           32`      
(can be particularly useful f.e. in debugging)
(*see also: ProcName() & ProcLine() functions*)

**\__DATE__** and  **\__TIME__**      
the build date and time, that is, the date-time when the executable was created, in the form: **`YYYYMMDD`** and **`HH:MM:SS`** respectively.       
f.e.: `? __DATE__ , __TIME__` -->  `20160824 12:27:30`    
(potentially useful f.e. in application versioning). 

**\__HARBOUR__**  
the *decimal* representation of the *hexadecimal* harbour version used to compile the source. (Three bytes: Major + Minor + Release). For example:    
`? __HARBOUR__` --> `197120`      
for `harbour 3.2` it will return `197120` which is `0x030200` in Hexadecimal notation,       
"deciphered" as: MajorVersion =`03` MinorVersion =`02` Release =`00`      
whereas for `harbour 3.4` (Viktor's fork) it will be: `197632` or `0x030400` in Hexadecimal.     
(*see also hb_Version() & Version() functions*)

------
[[Home]]