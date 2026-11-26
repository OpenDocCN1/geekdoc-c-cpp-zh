```
drop price;
run;
proc print data=test2 nobs;
run;
```

```
c. data cert2;
set cert.furnture;
if finish='oak' and price<200 then delete;
TotalPrice=price;
drop price;
run;
proc print data=test2 nobs;
run;
```

```
d. data test2;
set cert.furnture;
if finish='oak' and price<100 then do;
TotalPrice=price;
drop price;
end;
run;
proc print data=test2 nobs;
run;
```

# 2. Consider the IF-THEN statement shown below. When the statement is executed, which expression is evaluated first?

```
if finlexam>95
and research='A' or
(project='A' and present='A'))
then Grades='A+';
```

+   a. finlexam>95
+   b. research='A'
+   c. project='A' and present='A'
+   d. research='A' or (project='A' and present='A')

# 3. For the observation shown below, what is the result of the IF-THEN statements?

| Status | Type | Count | Action | Control |
|---|---|---|---|---|
| OK | 3 | 12 | E | Go |

```
if status='OK' and type=3
then Count+1;
if status='S' or action='E'
then Control='Stop';
```

+   a. Count = 12 Control = Go
+   b. Count = 13 Control =Stop
+   c. Count = 12 Control =Stop
+   d. Count = 13 Control = Go

# 4. Which of the following can determine the length of a new variable?