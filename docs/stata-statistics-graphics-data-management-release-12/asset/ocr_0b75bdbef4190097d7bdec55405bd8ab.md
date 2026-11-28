```
(variants) moptimize_init_evaluations(M, {"off"|"on"})
```

```
(variants) moptimize_init_verbos(M, {"on"|"off"})
```

# Step 3: Perform optimization or perform a single function evaluation

```
void moptimize(M)
real scalar _moptimize(M)
void moptimize_evaluate(M)
real scalar _moptimize_evaluate(M)
```

# Step 4: Post, display, or obtain results

```
void moptimize_result_post(M [, vctype])
void moptimize_result_display([M [, vctype ]])
real scalar moptimize_result_value(M)
real scalar moptimize_result_value0(M)
real rowvector moptimize_result_eq_coefs(M [, i])
real rowvector moptimize_result_coefs(M)
string matrix moptimize_result_colstripe(M [, i])
real matrix moptimize_result_scores(M)
real rowvector moptimize_result_gradient(M [, i])
real matrix moptimize_result_Hessian(M [, i])
real matrix moptimize_result_V(M [, i])
string scalar moptimize_result_Vtype(M)
real matrix moptimize_result_V_oim(M [, i])
real matrix moptimize_result_V_opg(M [, i])
real matrix moptimize_result_V_robust(M [, i])
```