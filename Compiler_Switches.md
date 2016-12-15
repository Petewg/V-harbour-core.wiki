[Back to Home]([[Home]])

Harbour compiler options (switches)
-----------------------------------
Notes: 
* All harbour compiler switches are prefixed by a minus `-` sign.   
* Any *trailing* minus `-` or plus `+` sign (where available) means `disable` or `enable` respectively.


```
Syntax:  harbour <file[s][.prg]|@file> [options]

Options:  
   -a               automatic memvar declaration
   
   -b               debug info
   
   -build           display detailed version info
   
   -credits         display credits
   
   -d<id>[=<val>]   #define <id>
   
   -es[<level>]     set exit severity
   
   -fn[:[l|u]|-]    set filename casing (l=lower u=upper)
   
   -fd[:[l|u]|-]    set directory casing (l=lower u=upper)
   
   -fp[:<char>]     set path separator
   
   -fs[-]           turn filename space trimming on or off (default)
   
   -g<type>         output type generated is <type> (see below)
   
      -gc[<type>]       output type: C source (.c) (default)
                        <type>: 0=compact (default) 1=normal 2=verbose
                            3=generate real C code
      -gh               output type: Harbour Portable Object (.hrb)
      -gd[.<destext>]   generate dependencies list into (.d) file
      -ge[<mode>]       error output <mode>: 0=Clipper (default)
                                             1=IDE friendly
                                       
   -i<path>         #include file search path
   
   -i[-|+]          disable/enable support for INCLUDE envvar
   
   -j[<file>]       generate i18n gettext file (.pot)
   
   -k<mode>         compilation mode (see below)
      -kc               clear all flags (strict Clipper mode)
      -kh[-]            Harbour mode (default)
      -ko[-]            allow operator optimizations
      -ki[-]            enable support for HB_INLINE (default)
      -kr[-]            runtime settings enabled
      -ks[-]            allow indexed assignment on all types
      -kx[-]            extended Xbase++ mode (default)
      -ku[-]            strings in user encoding
      -kd[-]            accept macros with declared symbols
      -km[+]            turn off macrotext substitution
      -kj[+]            turn off jump optimization in pcode
      
   -l               suppress line number information
   
   -m               compile module only
   
   -n[<type>]       no implicit starting procedure
                    <type>: 0=no implicit starting procedure
                            1=no starting procedure at all
                            2=add starting procedure if necessary
                            
   -o<path>         object file drive and/or path
   
   -p[<path>]       generate pre-processed output (.ppo) file
   
   -p+              generate pre-processor trace (.ppt) file
   
   -q               quiet
   
   -q0              quiet and don't display program header
   
   -q2              disable all output messages
   
   -ql              hide line counter gauge
   
   -r:<max>         set maximum number of preprocessor iterations
   
   -s[m]            syntax check only [minimal for dependencies list]
   
   -u[<file>]       use command def set in <file> (or none)
   
   -u+<file>        add command def set from <file>
   
   -undef:<id>      #undef <id>
   
   -v               variables are assumed M->
   
   -w[<level>]      set warning level number (0..3, default 1)
   
   -z               suppress shortcutting (.and. & .or.)
   
   @<file>          compile list of modules in <file>
```

Back to Home [[Home]]