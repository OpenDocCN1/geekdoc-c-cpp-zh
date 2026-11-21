The next step in optimizing the deployment is to determine the minimum values of the accuracies for a(A + B), a(A + C), and a(B + C) to improve the overall system accuracy. The governing equations for these are

+   1. 0.230 + 0.557 × a(A + B) ≥ 0.680
+   2. 0.233 + 0.537 × a(A + C) ≥ 0.680
+   3. 0.217 + 0.587 × a(B + C) ≥ 0.680.

Here, 0.680 is taken from the overall system accuracy. These reduce to

+   1. 0.557 × a(A + B) ≥ 0.450
+   2. 0.537 × a(A + C) ≥ 0.447
+   3. 0.587 × a(B + C) ≥ 0.463.

And, thus

+   1. a(A + B) ≥ 0.808
+   2. a(A + C) ≥ 0.832
+   3. a(B + C) ≥ 0.789.

This final set of inequalities describes the minimum binary classification accuracies required to warrant the initial aggregations. The results indicate that creating a good binary classifier for the original classes B and C is the likely best path forward. This is borne out by the following, which show the overall system accuracy when binary classifiers with 90% accuracy are created:

+   1. 0.230 + 0.557 × 0.90 = 0.731
+   2. 0.233 + 0.537 × 0.90 = 0.716
+   3. 0.217 + 0.587 × 0.90 = 0.745.

More pragmatically, once the accuracies of all available binary classifiers are determined, the highest predicted system accuracy, obtained from one of these three equations: (1) 0.230 + 0.557 × a(A + B); (2) 0.233 + 0.537 × a(A + C); and (3) 0.217 + 0.587 × a(B + C), is used to dictate which binary classifier, if any, to deploy.

In the example above, the three best binary classifiers found were a(A + B) = 0.881, a(A + C) = 0.904, and a(B + C) = 0.877. For these, the overall system accuracies are 0.721, 0.718, and 0.732, respectively. Thus, the binary classifier for distinguishing between classes B and C is deployed after the original classifier is used to distinguish class A from the combined set of classes B + C. This system has a 5.2% higher accuracy than the initial classifier and a 16.2% reduction in the error rate. The system schematic is shown in Figure 9.1.

# ## 9.3.2 Image Understanding

In order to illustrate the application of the Regional Optimization third-order meta-algorithmic pattern introduced in Section 6.4.6, a traffic image segmentation and object identification system was built. Three different segmentation engines (differentiated largely by the