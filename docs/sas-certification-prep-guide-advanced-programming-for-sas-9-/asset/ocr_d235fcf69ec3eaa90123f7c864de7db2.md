```
from prog1;
order by lname;
d. proc sql;
select fname, lname
from prog2
union corr
select fname, lname
from prog1
order by lname;
```