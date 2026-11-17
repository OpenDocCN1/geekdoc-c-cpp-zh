The best particular clusterizations are selected, which are ranked in ascending order of the value \( J \) are compared with clusterizations of a previous iteration \( \vec{G}^{r-1} = [\vec{z}_1^{r-1} \quad \vec{z}_2^{r-1} \quad \dots \quad \vec{z}_q^{r-1}] \) and are used in the formation of the matrix \( \vec{G}^r = [\vec{z}_1^r \quad \vec{z}_2^r \quad \dots \quad \vec{z}_q^r] \). The matrix \( \vec{C}^r \) is formed from “neighbors” of the best particular clusterizations of the matrix \( \vec{G}^r \). Thus, we define the operator \( R \) of the transformation \( \vec{Z}^{r-1} \xrightarrow{R} \vec{Z}^r \).

Step 3: The stoppage rule for the iteration scheme is the following: calculations are stopped on iteration \( r* \) if the condition:

\( J(\vec{Z}_r^{*+1}) - J(\vec{Z}_r^*) < \delta_r, \)

is held, where \( J(\vec{Z}_r^*) \) is the value of the criterion for the best particular clusterization of the iteration \( r \), \( \delta_r \) is the given value.

If we solve the clusterization problem in a broad sense, then initially the described algorithm is successively applied to the set, which contains only one attribute, then we select \( f \) clusterizations, which are the best according to the (7.14) criterion; later, using the method of successive addition of attributes we constitute \( f \times (m-1) \) ensembles consisting of two attributes, then again we select the best clusterizations using the clusterization criterion (7.14) and compare with the selected ones on the previous stage, and so on.

# ## 7.2 Computer Code for GMDH-Clustering Quality Criteria

# ### OKK.c program

```
// Okk.cpp : Defines the entry point for the console application.
//
#include "stdafx.h"
#include <stdlib.h>
#include <math.h>
#include <time.h>
#include <malloc.h>
#define EPS 1.e-012
#include <process.h>
#include <iostream.h>
#include <stdlib.h>
#define far
#define farfree free
#define farcalloc calloc
#define STROKA "<HR> \0"
```