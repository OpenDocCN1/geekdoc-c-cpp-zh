```
i=1;
while i<=npop
[oo,pp]=find(fit==sortfit(i));
[ii,jj]=size(pp);
for b=1:jj
    i=i+1;
    maxlen=pop(pop(b,1):maxlen)=pop(pp(b,1):maxlen);
end
i=i+1;
end
```

The program just evaluates a single generation and then generates a new population without evaluating it. Almost always, one needs to iterate the processes of evaluation, selection, and reproduction many times. Thus, define a variable number of generations just after the definition of the variable range in the main program. Next, add a for loop that iterates over the number of generations just defined. Finally, add a line that prints the best fitness value, and the corresponding coordinates, (x), at the end of each generation;

```
tofit=sum(fit);
prob=sortfit/tofit;
prob=cumsum(prob);
function repro=repro(npop,sortpop,prob,seed)
seed=rand2(1e6*seed);
for i=1:npop
    seed=rand2(1e6*seed);
    rnums(i)=seed;
end
rnums=sort(rnums);
if rnums(1)<1;
    while newin<=npop
    if (rnums(newIn)<prob(fitIn))
    repro(newIn,:) = sortpop(fitIn,:);
    newIn = newIn+1;
    else
    fitIn = fitIn + 1;
    end
    end
end
```

The function The LMfmlsqman serves for finding optimal solution of an overdetermined system of nonlinear equations in the least squares sense. The standard Levenberg-Marquardt algorithm was modified by Fletcher and coded in FORTRAN many years ago. This version of LMfmlsq is its complete MATLAB implementation complemented by setting parameters of iterations as options.