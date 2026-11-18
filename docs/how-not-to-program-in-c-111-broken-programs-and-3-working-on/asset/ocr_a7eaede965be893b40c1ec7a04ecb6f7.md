```
33 * Macro to print offset of the
34 * field in the structure
35 */
36 #define OFFSET(what) \
37 printf(#what " %d\n", int(&ptr->what));
38
39 int main()
40 {
41 // A structure for debugging the structure
42 struct end_block_struct *ptr = NULL;
43
44 printf("Structure size %d\n",
45 sizeof(end_block_struct));
46 OFFSET(next_512_pos);
47 OFFSET(next_8k_pos1);
48 OFFSET(next_8k_pos2);
49
50 OFFSET(prev_251_pos);
51 OFFSET(prev_8k_pos1);
52 OFFSET(prev_8k_pos2);
53
54 OFFSET(check_sum);
55 OFFSET(prev_32K_pos);
56 return (0);
57 }
```

(Next Hint 343. Answer 103.)

One large university computerized its class scheduling. Some course titles had to be abbreviated to make them fit into the length limits placed on them by the computer. Most courses abbreviated well, however "Human Sexuality, Intermediate Course" turned into "Sex Int. Course."