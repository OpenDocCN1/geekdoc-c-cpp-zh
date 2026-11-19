```
nearby(scottsdale, phoenix).
nearby(burnsville, minneapolis).
% Rules
hot(C) :- (weather(C, spring, hot), weather(C, fall, hot));
          (D==C, nearby(C, D), hot(D)).
cold(C) :- (weather(C, spring, cold), weather(C, fall, cold));
           (D==C, nearby(C, D), cold(D)).
```

By entering the "trace." goal in GNU Prolog, the following executions will be traced, which lists how each unification step is performed. To cancel the trace, enter the goal "notrace." For example, tracing the execution of the goal cold(X) and asking what city is cold, generate the following output.

```
| ?- trace.
The debugger will first creep -- showing everything (trace)
| ?- cold(X).

   1    1 Call: cold(_16) ?
   2    2 Call: weather(_16,spring,cold) ?
   2    2 Exit: weather(minneapolis,spring,cold) ?
   3    2 Call: weather(minneapolis,fall,cold) ?
   3    2 Exit: weather(minneapolis,fall,cold) ?
   1    1 Exit: cold(minneapolis) ?

X = minneapolis ? ;

   1    1 Redo: cold(minneapolis) ?
   2    2 Redo: weather(minneapolis,spring,cold) ?
   2    2 Fail: weather(_16,spring,cold) ?
   2    2 Call: _84==_16 ?
   2    2 Exit: _86==_16 ?
   3    2 Call: nearby(_16,_109) ?
   3    2 Exit: nearby(tempe,phoenix) ?
   4    2 Call: cold(phoenix) ?
   5    3 Call: weather(phoenix,spring,cold) ?
   5    3 Fail: weather(phoenix,spring,cold) ?
   5    3 Call: _157==phoenix ?
   5    3 Exit: _159==phoenix ?
   6    3 Call: nearby(phoenix,_182) ?
   6    3 Fail: nearby(phoenix,_170) ?
   4    2 Fail: cold(phoenix) ?
   3    2 Redo: nearby(tempe,phoenix) ?
   3    2 Exit: nearby(burnsville,minneapolis) ?
   4    2 Call: cold(minneapolis) ?
   5    3 Call: weather(minneapolis,spring,cold) ?
   5    3 Exit: weather(minneapolis,spring,cold) ?
   6    3 Call: weather(minneapolis,fall,cold) ?
   6    3 Exit: weather(minneapolis,fall,cold) ?
   4    2 Exit: cold(minneapolis) ?
   1    1 Exit: cold(burnsville) ?
```