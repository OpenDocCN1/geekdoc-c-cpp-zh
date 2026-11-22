
## Optimal Design of Queueing Systems

![](img/704c4163085b3594b6cf3b05535f948a_0_0.png)

Shaler Stidham, Jr.

University of North Carolina
Chapel Hill, North Carolina, U. S. A.

CRC Press
Taylor & Francis Group
Boca Raton London New York

CRC Press is an imprint of the Taylor & Francis Group, an informa business
A CHAPMAN & HALL BOOK

Chapman & Hall/CRC
Taylor & Francis Group
6000 Broken Sound Parkway NW, Suite 300
Boca Raton, FL 33487-2742

© 2009 by Taylor & Francis Group, LLC
Chapman & Hall/CRC is an imprint of Taylor & Francis Group, an Informa business

No claim to original U.S. Government works
Printed in the United States of America on acid-free paper
10 9 8 7 6 5 4 3 2 1

International Standard Book Number-13: 978-1-58488-076-9 (Hardcover)

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, please access www.copyright.com (http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.

Trademark Notice: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

## Library of Congress Cataloging-in-Publication Data

Stidham, Shaler.
Optimal design for queueing systems / Shaler Stidham Jr.
p. cm.
"A CRC title."
Includes bibliographical references and index.
ISBN 978-1-58488-076-9 (alk. paper)
1. Queueing theory. 2. Combinatorial optimization. I. Title.

T57.9.S75 2009
519.8'.2--dc22 2009003648

## Contents

- List of Figures v

- Preface ix

## 1 Introduction to Design Models 1

### 1.1 Optimal Service Rate 3

### 1.2 Optimal Arrival Rate 6

### 1.3 Optimal Arrival Rate and Service Rate 13

### 1.4 Optimal Arrival Rates for a Two-Class System 16

### 1.5 Optimal Arrival Rates for Parallel Queues 21

### 1.6 Endnotes 26

## 2 Optimal Arrival Rates in a Single-Class Queue 29

### 2.1 A Model with General Utility and Cost Functions 29

### 2.2 Generalizations of Basic Model 42

### 2.3 GI/GI/1 Queue with Probabilistic Joining Rule 45

### 2.4 Uniform Value Distribution: Stability 68

### 2.5 Power Criterion 72

### 2.6 Bidding for Priorities 77

### 2.7 Endnotes 80

## 3 Dynamic Adaptive Algorithms: Stability and Chaos 83

### 3.1 Basic Model 84

### 3.2 Discrete-Time Dynamic Adaptive Model 85

### 3.3 Discrete-Time Dynamic Algorithms: Variants 98

### 3.4 Continuous-Time Dynamic Adaptive Algorithms 101

### 3.5 Continuous-Time Dynamic Algorithm: Variants 106

### 3.6 Endnotes 107

## 4 Optimal Arrival Rates in a Multiclass Queue 109

### 4.1 General Multiclass Model: Formulation 109

### 4.2 General Multiclass Model: Optimal Solutions 113

### 4.3 General Multiclass Model: Dynamic Algorithms 124

### 4.4 Waiting Costs Dependent on Total Arrival Rate 129

### 4.5 Linear Utility Functions: Class Dominance 134

### 4.6 Examples with Different Utility Functions 153

### 4.7 Multiclass Queue with Priorities 158

### 4.8 Endnotes 170

### 4.9 Figures for FIFO Examples 172

## 5 Optimal Service Rates in a Single-Class Queue 177

### 5.1 The Basic Model 178

### 5.2 Models with Fixed Toll and Fixed Arrival Rate 182

### 5.3 Models with Variable Toll and Fixed Arrival Rate 184

### 5.4 Models with Fixed Toll and Variable Arrival Rate 185

### 5.5 Models with Variable Toll and Variable Arrival Rate 199

### 5.6 Endnotes 215

## 6 Multi-Facility Queueing Systems: Parallel Queues 217

### 6.1 Optimal Arrival Rates 217

### 6.2 Optimal Service Rates 255

### 6.3 Optimal Arrival Rates and Service Rates 258

### 6.4 Endnotes 277

## 7 Single-Class Networks of Queues 279

### 7.1 Basic Model 279

### 7.2 Individually Optimal Arrival Rates and Routes 280

### 7.3 Socially Optimal Arrival Rates and Routes 282

### 7.4 Comparison of S.O. and Toll-Free L.O. Solutions 284

### 7.5 Facility Optimal Arrival Rates and Routes 307

### 7.6 Endnotes 314

## 8 Multiclass Networks of Queues 317

### 8.1 General Model 317

### 8.2 Fixed Routes: Optimal Solutions 330

### 8.3 Fixed Routes: Dynamic Adaptive Algorithms 334

### 8.4 Fixed Routes: Homogeneous Waiting Costs 338

### 8.5 Variable Routes: Homogeneous Waiting Costs 339

### 8.6 Endnotes 342

## A Scheduling a Single-Server Queue 343

### A.1 Strong Conservation Laws 343

### A.2 Work-Conserving Scheduling Systems 344

### A.3 GI/GI/1 WCSS with Nonpreemptive Scheduling Rules 351

### A.4 GI/GI/1 Queue: Preemptive-Resume Scheduling Rules 355

### A.5 Endnotes 357

## References 359

## Index 369

## List of Figures

- 1.1 Total Cost as a Function of Service Rate 4

- 1.2 Optimal Arrival Rate, Case 1: r ≤ h/μ 8

- 1.3 Optimal Arrival Rate, Case 2: r > h/μ 8

- 1.4 Net Benefit: Contour Plot 20

- 1.5 Net Benefit: Response Surface 21

- 1.6 Arrival Control to Parallel Queues: Parametric Socially Optimal Solution 23

- 1.7 Arrival Control to Parallel Queues: Explicit Socially Optimal Solution 24

- 1.8 Arrival Control to Parallel Queues: Parametric Individually Optimal Solution 25

- 1.9 Arrival Control to Parallel Queues: Explicit Individually Optimal Solution 26

- 1.10 Arrival Control to Parallel Queues: Comparison of Socially and Individually Optimal Solutions 27

- 2.1 Characterization of Equilibrium Arrival Rate 33

- 2.2 Graph of the Function U'(λ) 40

- 2.3 Graph of the Function λU'(λ) 41

- 2.4 Graph of the Objective Function: λU'(λ) - λG(λ) 41

- 2.5 Graph of the Function U'(λ) 43

- 2.6 Equilibrium Arrival Rate. Case 1: U'(λ-) > π(λ) > U'(λ) 44

- 2.7 Equilibrium Arrival Rate. Case 2: U'(λ-) = π(λ) = U'(λ) 44

- 2.8 Graphical Interpretation of U(λ) as an Integral: Case 1 50

- 2.9 Graphical Interpretation of U(λ) as an Integral: Case 2 51

- 2.10 Graph of λU'(λ): Pareto Reward Distribution (α < 1) 56

- 2.11 Graph of Û(λ): M/M/1 Queue with Pareto Reward Distribution (α < 1) 56

- 2.12 Graph of λU'(λ): Pareto Reward Distribution (α > 1) 57

- 2.13 Graph of Û(λ): M/M/1 Queue with Pareto Reward Distribution (α > 1) 58

- 2.14 U(λ) for Three-Class Example 60

- 2.15 U'(λ) for Three-Class Example 61

- 2.16 λU'(λ) for Three-Class Example 63

- 2.17 Û(λ) for Three-Class Example (Case 1) 64

- 2.18 Û(λ) for Three-Class Example (Case 2) 64

- 2.19 $\mathcal{U}_i(\lambda), i = 1, 2, 3$, for Three-Class Example 65

- 2.20 $\lambda U^*(\lambda)$ for Example 3 67

- 2.21 $\hat{\mathcal{U}}(\lambda)$ for Example 3 68

- 2.22 Supply and Demand Curves: Uniform Value Distribution 69

- 2.23 An Unstable Equilibrium 70

- 2.24 Convergence to a Stable Equilibrium 71

- 2.25 Graphical Illustration of Power Maximization 74

- 2.26 Graph of Equilibrium Bid Distribution 81

- 3.1 Period-Doubling Bifurcations 95

- 3.2 Chaotic Cobweb 96

- 3.3 Arrival Rate Distribution 97

- 4.1 Class Dominance Regions for Individual and Social Optimization 153

- 4.2 Linear Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\lambda_1 - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\lambda_2 - \lambda_2/(1 - \lambda_1 - \lambda_2)$ 156

- 4.3 Linear Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\lambda_1 - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\lambda_2 - \lambda_2/(1 - \lambda_1 - \lambda_2)$ 156

- 4.4 Linear Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 64\lambda_1 - 9\lambda_1/(1 - \lambda_1 - \lambda_2) + 12\lambda_2$ 157

- 4.5 Linear Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\lambda_1 - 4\lambda_1/(1 - \lambda_1) + 9\lambda_2 - \lambda_2/((1 - \lambda_1)(1 - \lambda_1 - \lambda_2))$ 169

- 4.6 Linear Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 4\lambda_1 - .4\lambda_1/(1 - \lambda_1) + 6\lambda_2 - \lambda_2/((1 - \lambda_1)(1 - \lambda_1 - \lambda_2))$ 169

- 4.7 Square-Root Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 64\lambda_1 + 8\sqrt{\lambda_1} - 9\lambda_1/(1 - \lambda_1 - \lambda_2) + 15\lambda_2$ 172

- 4.8 Square-Root Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 24\lambda_1 + 8\sqrt{\lambda_1} - 9\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\lambda_2$ 172

- 4.9 Square-Root Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 24\lambda_1 + 8\sqrt{\lambda_1} - 9\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\lambda_2 - 0.1\lambda_2/(1 - \lambda_1 - \lambda_2)$ 173

- 4.10 Square-Root Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\lambda_1 + 16\sqrt{\lambda_1} - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\lambda_2 + 9\sqrt{\lambda_2} - \lambda_2/(1 - \lambda_1 - \lambda_2)$ 173

- 4.11 Logarithmic Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 3\lambda_2$ 174

- 4.12 Logarithmic Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 4\log(1 + \lambda_2) - 0.1\lambda_2/(1 - \lambda_1 - \lambda_2)$ 174

- 4.13 Logarithmic Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\log(1 + \lambda_2) - 0.1\lambda_2/(1 - \lambda_1 - \lambda_2)$ 175

- 4.14 Logarithmic Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 2\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\log(1 + \lambda_2) + 0.25\lambda_2/(1 - \lambda_1 - \lambda_2)$ 175

- 4.15 Quadratic Utility Functions: $\mathcal{U}(\lambda_1, \lambda_2) = 75\lambda_1 - \lambda_1^2 - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 14\lambda_2 - 0.05\lambda_2^2 - 0.5\lambda_2/(1 - \lambda_1 - \lambda_2)$ 176

- 5.1 M/M/1 Queue: Graph of $H(\lambda, \mu)$ ($h=1$) 180

- 5.2 M/M/1 Queue: Graph of $\psi(\mu)$ 190
