```
// Print out the highest score.
printf("The maximum test score is %d.\n", max);

// Print out how many people got the highest score.
// Do a singular and plural case.
if (numMax > 1)
    printf("%d people got the max score.\n", numMax);
else
    printf("1 person who got the max score.\n");

fclose(fin);

return 0;
}
```

*The array vals on page 296 stores the number of letters in the word version of each corresponding index. Thus, index zero stores 4, since there are 4 letters in the word zero and index one stores 3, since there are 3 letters in the word one.