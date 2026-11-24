```
dolowest    rdlong  t1,cmdPtr   't1 points to sexy will be written with
            add     cmdPtr,#4   'sum of pos of lowest item
            mov     t2,#0       't2 is sum of pos

:loopLines  mov     n,linesNpanel 'Loop over panel
            mov     x,longsNline  'Loop over line
            sub     x,#2
            mov     val,#15       'Reset val
:loop       rdlong  old,src     'Loop over longpixels
            add     src,#4
            mov     m,#8
            mov     new,#0

:limit      mov     tmp,old
            and     tmp,#15
            cmp     tmp,val wc    'c set if v1<v2
if_c        add     new,#15
if_c        sub     val,#1
if_c        mov     t3,x        't3 is pos of lowest item
            ror     new,#4
            ror     old,#4
            djnz    m,#limit

            add     dest,#4
            djzn    x,#:loop    'Loop over longpixels
            add     t2,t3
            add     src,#8
            add     dest,#8
            djzn    n,#:loopLines 'Loop over lines
            wrlong  t2,t1
            jmp     #cmdLoop
```

# # Track a Pattern

We've gone from tracking an active, bright spot to following a passive line on an artificial background. Now it's time to track a passive pattern in the real world. Our goal for this section is to develop an algorithm and pattern that will steer the robot in practically any environment. As an experiment, take a look around you and imagine what type of pattern would stand out in our typical cluttered world—in computer vision terms, we're looking for an appropriate fiducial pattern. In most places, a barcode-like pattern of repeated black and white lines should do well. This pattern