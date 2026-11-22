```
tbb::parallel_for(0, n,
 [&](int i) { statement();
 });
```

+   > Intel Cilk Plus

```
#include <cilk/cilk.h>
 ...
 cilk_for (i = 0; i < n; i++) {
 Statement;
 }
```

+   > Task parallelism

```
ANNOTATE_SITE_BEGIN(qsort);
 ANNOTATE_TASK_BEGIN(qsort_low);
 Qsort(less_eq_array);
 ANNOTATE_TASK_END(qsort_low);
 ANNOTATE_TASK_BEGIN(qsort_high);
 Qsort(greater_array);
 ANNOTATE_TASK_END(qsort_high);
 ANNOTATE_SITE_END(qsort);
```

+   > Intel TBB (using lambda expressions)

```
#include <tbb/tbb.h>
 ...
 tbb::parallel_invoke(
 [&] { qsort(less_eq_array); },
 [&] { qsort(greater_array); }
 );
```

+   > Intel Cilk Plus

```
#include <cilk/cilk.h>
 ...
 // version 1 for function calls
 cilk_spawn Qsort(less_eq_array);
 Qsort(greater_array);
 cilk_sync;

 // version 2 for general statements wrapped in lambda expressions
 cilk_spawn [i] (statement-1)();
 statement-2
 cilk_sync;
```

The first version is simple because the two statements are function calls. Note that cilk_spawn is not needed on the last task before the cilk_sync. The second version assumes arbitrary statements, so lambda expressions are used to create functions for all but the last statement.

+   > Locks for Intel TBB and Intel Cilk Plus

```
static int my_lock;
 ...
```