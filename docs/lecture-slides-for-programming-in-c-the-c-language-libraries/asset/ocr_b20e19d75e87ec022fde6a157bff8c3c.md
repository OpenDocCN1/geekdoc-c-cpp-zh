+   - must ensure that rounding does not cause interval to no longer bracket result that would be obtained by (exact) real interval arithmetic
+   - need to select shortest interval that contains result that would be obtained from (exact) real interval arithmetic
+   - lower bound of result must be computed with rounding downwards
+   - upper bound of result must be computed with rounding upwards
+   - using rounding in this way ensures that resulting interval will bracket idealized (exact real) interval