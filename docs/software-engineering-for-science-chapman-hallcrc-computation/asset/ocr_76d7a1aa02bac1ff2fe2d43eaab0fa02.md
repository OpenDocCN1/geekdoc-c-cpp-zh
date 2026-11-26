# # Chapter 5

# ## Preserving Reproducibility through Regression Testing

Daniel Hook

+   5.1 Introduction . . . . . . . . . . . . . . . . . . . . . . . . 119
+     5.1.1 Other Testing Techniques . . . . . . . . . . . . . . . . 120
+     5.1.2 Reproducibility . . . . . . . . . . . . . . . . . . . . . 121
+     5.1.3 Regression Testing . . . . . . . . . . . . . . . . . . . 122
+   5.2 Testing Scientific Software . . . . . . . . . . . . . . . . . 123
+     5.2.1 The Oracle and Tolerance Problems . . . . . . . . . . . 123
+       5.2.1.1 Sensitivity Testing . . . . . . . . . . . . . . . . 125
+     5.2.2 Limitations of Regression Testing . . . . . . . . . . . 125
+   5.3 Regression Testing at ESG . . . . . . . . . . . . . . . . . . 126
+     5.3.1 Building the Tools . . . . . . . . . . . . . . . . . . . 127
+       5.3.1.1 Key Lesson . . . . . . . . . . . . . . . . . . . . . 129
+     5.3.2 Selecting the Tests . . . . . . . . . . . . . . . . . . . 129
+       5.3.2.1 Key Lessons . . . . . . . . . . . . . . . . . . . . 130
+     5.3.3 Evaluating the Tests . . . . . . . . . . . . . . . . . . 130
+       5.3.3.1 Key Lessons . . . . . . . . . . . . . . . . . . . . 130
+     5.3.4 Results . . . . . . . . . . . . . . . . . . . . . . . . 131
+   5.4 Conclusions and Future Work . . . . . . . . . . . . . . . . . 132

# ### 5.1 Introduction

This chapter describes an approach to software testing that is known to software engineers as regression testing. To the mathematically minded scientist the word “regression” is strongly associated with the statistical machinery for fitting equations and models to data. It is therefore necessary to open this chapter with an important clarification: software regression testing is not (necessarily) a statistical approach to testing and does not involve the fitting of