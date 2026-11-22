
## CHAPTER 19 Fourier Approximation 524

### 19.1 Curve Fitting with Sinusoidal Functions 525

### 19.2 Continuous Fourier Series 531

### 19.3 Frequency and Time Domains 534

### 19.4 Fourier Integral and Transform 538

### 19.5 Discrete Fourier Transform (DFT) 540

### 19.6 Fast Fourier Transform (FFT) 542

### 19.7 The Power Spectrum 549

### 19.8 Curve Fitting with Software Packages 550

### Problems 559

## CHAPTER 20 Curve Fitting 561

### Case Studies: Curve Fitting 561

### 20.1 Linear Regression and Population Models (Chemical/Bio Engineering) 561

### 20.2 Use of Splines to Estimate Heat Transfer (Civil/Environmental Engineering) 565

### 20.3 Fourier Analysis (Electrical Engineering) 567

### 20.4 Analysis of Experimental Data (Mechanical/Aerospace Engineering) 568

### Problems 570

## EPILOGUE: PART FIVE 580

### PT5.4 Trade-Offs 580

### PT5.5 Important Relationships and Formulas 581

### PT5.6 Advanced Methods and Additional References 583

## PART SIX NUMERICAL DIFFERENTIATION AND INTEGRATION 585

### PT6.1 Motivation 585

### PT6.2 Mathematical Background 595

### PT6.3 Orientation 597

## CHAPTER 21 Newton-Cotes Integration Formulas 601

### 21.1 The Trapezoidal Rule 603

### 21.2 Simpson's Rules 613

### 21.3 Integration with Unequal Segments 622

### 21.4 Open Integration Formulas 625

### 21.5 Multiple Integrals 625

### Problems 627

## CHAPTER 22 Integration of Equations 631

### 22.1 Newton-Cotes Algorithms for Equations 631

### 22.2 Romberg Integration 632

### 22.3 Adaptive Quadrature 638

### 22.4 Gauss Quadrature 640

### 22.5 Improper Integrals 648

### Problems 651

## CHAPTER 23 Numerical Differentiation 653

### 23.1 High-Accuracy Differentiation Formulas 653

### 23.2 Richardson Extrapolation 656

### 23.3 Derivatives of Unequally Spaced Data 658

### 23.4 Derivatives and Integrals for Data with Errors 659

### 23.5 Partial Derivatives 660

### 23.6 Numerical Integration/Differentiation with Software Packages 661

### Problems 668

## CHAPTER 24 Case Studies: Numerical Integration and Differentiation 671

### 24.1 Integration to Determine the Total Quantity of Heat (Chemical/Bio Engineering) 671

### 24.2 Effective Force on the Mast of a Racing Sailboat (Civil/Environmental Engineering) 673

### 24.3 Root-Mean-Square Current by Numerical Integration (Electrical Engineering) 675

### 24.4 Numerical Integration to Compute Work (Mechanical/Aerospace Engineering) 678

### Problems 682

## EPILOGUE: PART SIX 692

### PT6.4 Trade-Offs 692

### PT6.5 Important Relationships and Formulas 693

### PT6.6 Advanced Methods and Additional References 693

## PART SEVEN ORDINARY DIFFERENTIAL EQUATIONS 697

### PT7.1 Motivation 697

### PT7.2 Mathematical Background 701

### PT7.3 Orientation 703

## CHAPTER 25 Runge-Kutta Methods 707

### 25.1 Euler's Method 708

### 25.2 Improvements of Euler's Method 719

### 25.3 Runge-Kutta Methods 727

### 25.4 Systems of Equations 737

### 25.5 Adaptive Runge-Kutta Methods 742

### Problems 750

## CHAPTER 26 Stiffness and Multistep Methods 752

### 26.1 Stiffness 752

### 26.2 Multistep Methods 756

### Problems 776

## CHAPTER 27 Boundary-Value and Eigenvalue Problems 778

### 27.1 General Methods for Boundary-Value Problems 779

### 27.2 Eigenvalue Problems 786

### 27.3 ODEs and Eigenvalues with Software Packages 798

### Problems 805

## CHAPTER 28 Case Studies: Ordinary Differential Equations 808

### 28.1 Using ODEs to Analyze the Transient Response of a Reactor (Chemical/Bio Engineering) 808

### 28.2 Predator-Prey Models and Chaos (Civil/Environmental Engineering) 815

### 28.3 Simulating Transient Current for an Electric Circuit (Electrical Engineering) 819

### 28.4 The Swinging Pendulum (Mechanical/Aerospace Engineering) 824

### Problems 828

## EPILOGUE: PART SEVEN 838

### PT7.4 Trade-Offs 838

### PT7.5 Important Relationships and Formulas 839

### PT7.6 Advanced Methods and Additional References 839

### PT8.1 Motivation 843

### PT8.2 Orientation 846

## CHAPTER 29 Finite Difference: Elliptic Equations 850

### 29.1 The Laplace Equation 850

### 29.2 Solution Technique 852

### 29.3 Boundary Conditions 858

### 29.4 The Control-Volume Approach 864

### 29.5 Software to Solve Elliptic Equations 867

### Problems 868

## CHAPTER 30 Finite Difference: Parabolic Equations 871

### 30.1 The Heat-Conduction Equation 871

### 30.2 Explicit Methods 872

### 30.3 A Simple Implicit Method 876

### 30.4 The Crank-Nicolson Method 880

### 30.5 Parabolic Equations in Two Spatial Dimensions 883

### Problems 886

## CHAPTER 31 Finite-Element Method 888

### 31.1 The General Approach 889

### 31.2 Finite-Element Application in One Dimension 893

### 31.3 Two-Dimensional Problems 902

### 31.4 Solving PDEs with Software Packages 906

### Problems 910

## CHAPTER 32 Case Studies: Partial Differential Equations 913

### 32.1 One-Dimensional Mass Balance of a Reactor (Chemical/Bio Engineering) 913

### 32.2 Deflections of a Plate (Civil/Environmental Engineering) 917

### 32.3 Two-Dimensional Electrostatic Field Problems (Electrical Engineering) 919

### 32.4 Finite-Element Solution of a Series of Springs (Mechanical/Aerospace Engineering) 922

### Problems 926

## EPILOGUE: PART EIGHT 929

### PT8.3 Trade-Offs 929

### PT8.4 Important Relationships and Formulas 929

### PT8.5 Advanced Methods and Additional References 930

## APPENDIX A: THE FOURIER SERIES 931

## APPENDIX B: GETTING STARTED WITH MATLAB 933

## APPENDIX C: GETTING STARTED WITH MATHCAD 941

## BIBLIOGRAPHY 952

## INDEX 955

## PREFACE

It has been over twenty years since we published the first edition of this book. Over that period, our original contention that numerical methods and computers would figure more prominently in the engineering curriculum—particularly in the early parts—has been dramatically borne out. Many universities now offer freshman, sophomore, and junior courses in both introductory computing and numerical methods. In addition, many of our colleagues are integrating computer-oriented problems into other courses at all levels of the curriculum. Thus, this new edition is still founded on the basic premise that student engineers should be provided with a strong and early introduction to numerical methods. Consequently, although we have expanded our coverage in this new edition, we have tried to maintain many of the features that made the first edition accessible to both lower- and upper-level undergraduates. These include:

- Problem Orientation. Engineering students learn best when they are motivated by problems. This is particularly true for mathematics and computing. Consequently, we have approached numerical methods from a problem-solving perspective.

- Student-Oriented Pedagogy. We have developed a number of features to make this book as student-friendly as possible. These include the overall organization, the use of introductions and epilogues to consolidate major topics and the extensive use of worked examples and case studies from all areas of engineering. We have also endeavored to keep our explanations straightforward and oriented practically.

- Computational Tools. We empower our students by helping them utilize the standard “point-and-shoot” numerical problem-solving capabilities of packages like Excel, MATLAB, and Mathcad software. However, students are also shown how to develop simple, well-structured programs to extend the base capabilities of those environments. This knowledge carries over to standard programming languages such as Visual Basic, Fortran 90 and C/C++. We believe that the current flight from computer programming represents something of a “dumbing down” of the engineering curriculum. The bottom line is that as long as engineers are not content to be tool limited, they will have to write code. Only now they may be called “macros” or “M-files.” This book is designed to empower them to do that.

Beyond these five original principles, the sixth edition has a number of new features:

- New and Expanded Problem Sets. Most of the problems have been modified so that they yield different numerical solutions from previous editions. In addition, a variety of new problems have been included.

- New Material. New sections have been added. These include Brent’s methods for both root location and optimization, and adaptive quadrature.

- New Case Studies: Several interesting new case studies have been developed.
