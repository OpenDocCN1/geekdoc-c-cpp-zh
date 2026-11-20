# Profile of Cache Misses

```
# To display the perf.data header info, please use --header/--header-only options.
#
# dso: array_sum
# Samples: 25K of event 'cache-misses:u'
# Event count (approx.): 256620000
#
# Children            Self            Command           Symbol
# ........ ........ ........ ........ ........ ........ ........ ........ ........ ........
#
99.99% | 0.00% array_sum [.] __libc_start_main
|
|---__libc_start_main
0x46e258d4c544155
99.99% | 3.67% array_sum [.] main
|
|---main
__libc_start_main
0x46e258d4c544155
93.74% | 93.73% array_sum [.] naive_sum
|
|---naive_sum
main
__libc_start_main
0x46e258d4c544155
2.58% | 2.58% array_sum [.] improved_sum
|
|---improved_sum
main
__libc_start_main
0x46e258d4c544155
[text deleted]
```