+   * Polynom — a class with a list of monomials; facilitates work on polynomials.
+   * Partial Descriptor — a class that encapsulates work with partial descriptors; it calculates the criterion value and creates a polynomial for a current set of indices.
+   * Criterion Correction — implementation of the algorithm described above.
+   * GMDH — a class using the MIA implementation. It uses all other classes described above explicitly or implicitly.

In addition, we use an open source Zenatics library [5] to perform operations on matrices. This library was used as it is free, it has the implementation of all needed matrices operations and is easy for use.

# 3.3.1 Building sources

In order to build sources you need to do the following:

+   Step 1: Run Visual Studio (we used VS 2008 but it should be possible to also use earlier versions).
+   Step 2: Select File/New/Project.
+   Step 3: Choose Win32 as the Project type and “Win32 Console Application” as the template.
+   Step 4: Specify the name for the project and its location, click “OK”.
+   Step 5: The Win32 application wizard should appear. Press the “Next” button.
+   Step 6: Check “Empty project” and click finish.
+   Step 7: In Solution Explorer, right click on created solution.

+   Step 8: Select Add/“Existing Item” and add the following list of files:

+   Step 8.1: Zenanatics lib sources: kiss_fft-guts.h, cmatrix.c, cmatrix.h, cplot.h, cplot.h, kiss_fft.c, kiss_fft.h, Matrix.cpp, Matrix.h.
+   Step 8.2: GMDH MIA sources: CriterionCorrection.h, GMDH.h, Godel.h, indexSorter.h, PartialDescriptor.h, PartialDescriptorFactory.h, polynom.h, primenumber.h.
+   Step 8.3: GMDH MIA test sources: CriterionCorrection Test.h, GMDHtest.h, godeltest.h, indexSorterTest.h, partial descriptorortest.h, polynomtest.h, primenumbertest.h, testrun.cpp.