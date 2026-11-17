+   - `correct.m` — defines the resulting clusters, their centers and objects of the obtained clusters.
+   - `correctSystem.m` — realizes merging of similar objects to the new object with safe information of indexes of based objects from the input data set.
+   - `getCondFor.m` — function for the calculation of conditions for some object in a defined cell of the search space.
+   - `getWorst.m` — gets the object of the cell with the worst conditions in the cell.
+   - `initBees.m` — initializes a method on each iteration.
+   - `myNaturalSelection.m` — realizes natural selection: objects are left in cells with the best conditions for them.
+   - `readme.txt` — about-file.
+   - `sample.mat` — MATLAB-file with the test sample of synthetic data.

In the next subsections, an overview of the program realizing the main steps of the proposed multiagent clustering method, using MATLAB, is presented.

# 8.4.1 Moving of agents

The moving of agents (Stages 2 and 3 from Section 8.3) is implemented in the functions: beesMoving.m (Stage 2) and beesTraveling.m (Stage 3).

At the start of beesMoving.m, the function beesMoving is defined (line 1). The parameters of the function are: inNaturalSystem is the base matrix of the cells; inBees is the array of agents with information about them; sample is the sample of the objects (contains information about the values of the features of each object); idxHaveObjects is the array of information about the coordinates of the cells with some objects (it is considered that bees exchange information about the sources with objects, that's why in modeling, agents know about the cells with objects). As a result, the function returns a changed matrix with information about the cells outNaturalSystem and a changed array of agents outBees.

The cycle of each agent i moving starts (line 3).

```
1. function [outNaturalSystem, outBees] = beesMoving(inNaturalSystem, inBees, sample, idxHaveObjects)
2.
3. for i=1:size(inBees,2)
```

In the first cycle, it is defined that an agent has no object to transport (line 4); the cell is then chosen randomly (lines 5–7).

```
4. inBees(i).has = -1;
```