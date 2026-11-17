# Algorithm 5.5 Main iteration function (part 2)

Precondition: from Algorithm 5.4

```
1 function Main12()[(from Algorithm 5.4)
2 xin_col = size(xin) ▷ size of the input
3 N_trn = qwe1 · N_Prediction ▷ dimension
4 best_pop = final_pop ▷ assign best_pop
5 yout ← multip() ▷ Sec. 5.13
6 yout ← yout^T ▷ transpose yout
7 Re = ABS(y-yout) ▷ compute the data set
8 MRe.Train = Σ10 Re / 10 ▷ compute training set from 1–10
9 MRe.Predict = Σ15 Re / 5 ▷ compute prediction set from 11–15
10 return End
```

![](bbox=[0.205, 0.485, 0.805, 0.815])

Fig. 5.3. Output plot of y vs yout^T.