contains 32 hexadecimal digits (consisting a-z and o-9), e.g., ; input_cache/html/foo7a3f22c4309d400eff95de0e8bddac71.rds.

As documented on the help page ?xfun: : cache_rds, there are two common cases in which you may want to invalidate the cache: 1) the code in the expression to be evaluated has changed; z) the code uses an external variable, and the value of that variable has changed. Next we will explain how these two ways of cache invalidation work, as well as how to keep multiple copies of the cache corresponding to different versions of the code.

# 14.9.1 Invalidate the cache by changing code in the expression

When you change the code in cache_rds () (e.g., from cache_rds ({x + 1}) to cache_rds({x + 2})), the cache will be automatically invalidated and the expression will be re-evaluated. However, please note that changes in white spaces or comments do not matter. Or generally speaking, as long as the change does not affect the parsed expression, the cache will not be invalidated. For example, the two expressions passed to cache_rds () below are essentially identical:

```
res <- xfun::cache_rds({
  Sys.sleep(3);
  x<-1:10; # semi-colons won't matter
  x+1
})
```

```
res <- xfun::cache_rds({
  Sys.sleep(3)
  x <- 1:10 # a comment
  x + 1 # feel free to make any changes in white spaces
})
```

Hence if you have executed cache_rds () on the first expression, the second expression will be able to take advantage of the cache. This feature is helpful because it allows you make cosmetic changes in your code without invalidating the cache.

If you are not sure if two versions of code are equivalent, you may try the parse_code () below:

```
parse_code <- function(expr) {
  deparse(substitute(expr))
}
# white spaces and semi-colons do not matter
parse_code({x+1})
```