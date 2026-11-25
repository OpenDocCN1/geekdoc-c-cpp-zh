criticised for derogatory comments about women, yet when controlling for other pertinent predictors, respondents' gender did not matter for evaluations of Trump.

# CONCLUSION

Through this rather long chapter, we have gone through all of the analysis a quantitative social scientist engages in when tackling a new research project. The chapter has allowed us to practise the skills we learned in the previous 12 chapters and see how we link the different techniques to examine and understand a dataset and statistical models. Hopefully, having gone through this book, and this chapter in particular, you will be more confident in successfully carrying out your own QSS research project in R.

# APPENDIX: SAVING DATA

If we wanted to save our datasets after all the work we just put in, the following is a reminder of the code of how to do so.

```
write.dta(nes, file="neschapter.data")
write.dta(nes2, file="neschapter2.data")
```

# R PACKAGES USED IN THIS CHAPTER

+   - car
+   - coefplot
+   - descr
+   - foreign
+   - ggplot2
+   - gridExtra
+   - lmtest
+   - sandwich

# R FUNCTIONS USED IN THIS CHAPTER

+   - abline() – add reference line for plot()
+   - as.factor() – convert variable to factor
+   - as.numeric() – convert variable to numeric
+   - boxTidwell() – Box-Tidwell test for transforming predictors