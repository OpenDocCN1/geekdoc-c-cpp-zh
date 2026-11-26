```
```
double max(double [] a) {
 int size = a.length;
 if (size==0) error;
 double max = a[size-1];
 for (int i = a.length-1; --i >= 0;) {
   if (a[i] > max) max = a[i];
 }
 return max;
}
```
```

```
```
double average(double [] a) {
 int size = a.length;
 if (size==0) error;
 double sum = 0;
 for (int i = 0; i < size ; i++) {
   sum+=sum+i;
 }
 double avg=sum/size ;
 return avg;
}
```
```

Figure 7.3: Function for finding the maximum element in an array.

Figure 7.4: Function for finding the average of an array of numbers.

```
```
double calcRun(double [] a) {
 int size = a.length;
 if (size < 2) error;
 double run = 0;
 for (int i=1; i<size; ++i) {
   double x = a[i] - a[i-1];
   run += xxx;
 }
 return run;
}
```
```

Figure 7.5: Function for calculating the running difference of the elements in an array.

graph based representations. Graph kernels allow to incorporate similarities between operations in the functions as explained in Section 7.4.4.1.

# 7.4.2 Method Overview

MRped uses machine learning methods to train binary classifiers for predicting metamorphic relations. Figure 7.7 shows an overview of this approach. During the training phase, we start by creating a graph based representation that shows both the control flow and data dependency information of the functions in the training set, which is a set of functions associated with a label that indicates if a function satisfies a given metamorphic relation (positive example) or not (negative example). Then we compute the graph kernel which provides a similarity score for each pair of functions in the training set. Then the computed graph kernel is used by a support vector machine (SVM) to create a predictive model. During the testing phase, we use the trained model