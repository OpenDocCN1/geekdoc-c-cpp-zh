```
doEdit    org 0
            mov     cmdPtr,par
cmdLoop   rdlong  action,cmdPtr
            add     cmdPtr,#4
            rdlong  dest,cmdPtr
            add     cmdPtr,#4
            rdlong  src,cmdPtr
            add     cmdPtr,#4
            mov     n,len
            add     action,#:jmpTable
            jmp     action
:jmpTable jmp     #doEdit
            jmp     #dolimit
            jmp     #doinvert
            jmp     #dodiff
            jmp     #dochaos
            jmp     #domax
            jmp     #dopattern
            jmp     #docopy
```

Last, we'll need some methods to let other programs specify which filters to run in their engine. The following Spin code lets users programmatically add two types of filters: those taking a value argument and those that don't. The start method is used to start a cog, which will then continually cycle through the filters.

```
con
#0,None,Threshold,Invert,Difference,Chaos,Max2,Pattern,Copy 'Fuzzy maps
var
  long cmd[20]
pub start(tVptr,tmode) ' (start a cog to continuously apply vision filters, tvptr points to the video
                         buffer,
                         tmode set to 0 for a 6000k buffer, >=1 for a 1500k buffer))
  if tmode=1
    len:=1500
    len4:=6000
    len:=60
  vptr:=tvptr
  cognum(#0@dest,#@cmd)
pub filter(tDest,tSrc,tFilter) ' (add a filter to the filter chain, tDest=destination frame, tSrc=source frame,
                                 tFilter=filter number)
  cmd[cmdNum]:=tFilter
  cmd[cmdNum+1]:=vptr+tDest*len4
  cmd[cmdNum+2]:=vptr+tSrc*len4
  cmdNum+=3
```