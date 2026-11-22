+   Task parallelism — To model that the two Qsort calls may execute in parallel. Notice that this example also uses recursion:

```
// Qsort sorts the array a in place, and uses modeled recursive parallelism
void Qsort(array a) {
  if (a is small enough, sort it directly and return.
  // Otherwise, pick an element e from array a.
  // Rearrange the elements within a so that it is partitioned in 3 parts
  //   e = array[e]; e = elements > e]
  //   array less_eq_qsort be a reference to the first partition of a
  // Let array greater_qsort be a reference to the last partition of a
  // Recursively apply Qsort to each of these array references, in parallel.
  ANNOTATE_SITE_BEGIN(qsort);
    ANNOTATE_TASK_BEGIN(qsort_low);
      Qsort(less_eq_array);
    ANNOTATE_TASK_END(qsort_low);
    ANNOTATE_TASK_BEGIN(qsort_high);
      Qsort(greater_array);
    ANNOTATE_TASK_END(qsort_high);
  ANNOTATE_SITE_END(qsort);
}
```

+   Nested parallelism — This example is an extract from the Tachyon ray tracing example that ships with Advisor:

```
// Inner loop nest (simplified) from Ray Tracing sample program tachyon_Advisor.
// Two nested loops on y and x, each inner iteration renders
// one pixel in a rectangular grid.
// Processing one pixel is independent of every other pixel, so they
// can all be done in parallel. This is modeled using nested parallelism.
ANNOTATE_SITE_BEGIN(allRows);
  for (int y = istrt; y < stop; y++) {
    ANNOTATE_SITE_BEGIN(eachRow);
    ANNOTATE_SITE_BEGIN(allColumns);
      for (int x = istrt; x < stop; x++) {
        ANNOTATE_TASK_BEGIN(eachColumn);
          color_t c = render_one_pixel (x, y, .);
          put_pixel(c);
        ANNOTATE_TASK_END(eachColumn);
      }
    ANNOTATE_SITE_END(allColumns);
    ANNOTATE_TASK_END(eachRow);
  }
ANNOTATE_SITE_END(allRows);
```

# Lock Annotations

Lock annotations can be used to pretend to protect access to shared data by multiple tasks. Note that you usually add lock annotations only after you have run the Correctness tool and have found cases of unprotected data sharing that need to be fixed.