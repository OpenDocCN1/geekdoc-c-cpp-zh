Flat profile:

Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total
   time   seconds   seconds    calls  s/call  s/call  name
  89.48      7.55     7.55         1     7.55     7.55  naive_matmul(
                              double const (*) [1024],
                              double const (*) [1024],
                              double (*) [1024])
  11.23      8.50     0.95         1     0.95     0.95  improved_matmul(
                              double const (*) [1024],
                              double const (*) [1024],
                              double (*) [1024])
   0.12      8.51     0.01
   0.00      8.51     0.00         1     0.00     0.00 main
 _GLOBAL__sub_I__Z12naive_matmulPA1024_KdS1_PA1024_d