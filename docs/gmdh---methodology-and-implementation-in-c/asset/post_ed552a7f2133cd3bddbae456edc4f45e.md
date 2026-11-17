
The moving of agents (Stage II and III) can sometimes be carried out for better search space exploring and transporting of the chosen objects.

Stage 4: Natural selection. Leaving the objects in the cells with the best conditions for them. Each agent can leave an instance (copy) of an object in more than one position. That’s why after transporting, each object can be located in more than one cell and selection is needed: each object must stay in just one cell.

Thus, each object stays in the cell with the best conditions:

$(g, w) = \arg\min_{l,p} D(C^{l,p}, o_r) \cdot (1 - D_n(C^{l,p}, o_r)), \quad \forall l, p = \overline{1, m}$

where $(g, w)$ is the cell with the best conditions for object $o_r$ of agent $r$.

Stage 5: Merging of objects in the cells. After some execution of Stages 2-4, merging the objects in the cells is carried out, which is necessary for better aggregation of the objects in the clusters. All objects in each cell are merged to one new object. The coordinates of the new objects are equal to the coordinates of the center of the base objects in the cell:

$x_i^{(l,p)} = \frac{1}{N(l,p)} \sum_{o \in O^{(l,p)}} x_i^{(l,p)}, \quad \forall i = \overline{1, n},$

where $O^{(l,p)}$ is the set of objects in cell $(l,p)$, $N^{(l,p)}$ is the number of objects in cell $(l,p)$, $n$ is the number of features, $x_i^{(l,p)}$ is the coordinates of the new merged object in cell $(l,p)$. During the following iterations, agents work with new merged objects.

## 8.4 Computer Code for Multiagent Clustering

The code of the proposed multiagent clustering method is presented in detail (see the directory of Chapter 8 in the attached CD-ROM).

The project consists of the following files:

- `beesClustering.m` — is the main module, which uses functions from other units for multiagent clustering realization based on bee behavior modeling.
- `beesMoving.m` — a module which realizes finding objects to transport them to other cells.
- `beesTraveling.m` — realizes agents traveling in the search space with the purpose of leaving the transported object in cells with similar objects.
- `calcDistance.m` — realizes the calculation of Euclidian distance between two points and some other parameters.
- `correct.m` — defines the resulting clusters, their centers and objects of the obtained clusters.
- `correctSystem.m` — realizes merging of similar objects to the new object with saving information of indexes of base objects from the input data set.
- `getCondFor.m` — function for the calculation of conditions for some object in a defined cell of the search space.
- `getWorst.m` — gets the object of the cell with the worst conditions in the cell.
- `initBees.m` — initializes a method on each iteration.
- `myNaturalSelection.m` — realizes natural selection: objects are left in cells with the best conditions for them.
- `readme.txt` — about-file.
- `sample.mat` — MATLAB-file with the test sample of synthetic data.

In the next subsections, an overview of the program realizing the main steps of the proposed multiagent clustering method, using MATLAB, is presented.

### 8.4.1 Moving of agents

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
4.     inBees(i).has = -1;
5.     idxTN = round(rand(1,1)*(size(idxHaveObjects,2)-1))+1;
6.     tN(1) = idxHaveObjects(idxTN).x;
7.     tN(2) = idxHaveObjects(idxTN).y;
```

If the chosen coordinates of the cell are correct (line 8) then all cases of Stage 2 described in Section 8.3 are implemented: if there is one object in the cell then lines 10-15 are implemented, if there are two objects in the cell (lines 16-21) and if more than two objects are in the cell then lines 22-30 are implemented. Implementation of these cases is understandable and simple. In the third case, the function `getWorst` is used. This function will now be considered.

```
8.     if (length(find(tN>0))==2) & (length(find(tN<=size(inNaturalSystem,2)))==2)
9.         %check the position tN
10.        if (inNaturalSystem(tN(1), tN(2)).cnt==2) & (rand(1,1)>0.5)
11.            fprintf('\n Bee jumps up when 2 in current\n');
12.            inNaturalSystem(tN(1), tN(2)).objects(round(1+(rand(1,1)*(length(inNaturalSystem(tN(1), tN(2)).objects)-1))));
13.            inNaturalSystem(tN(1), tN(2)).objects(round(1+(rand(1,1)*(length(inNaturalSystem(tN(1), tN(2)).objects)-1))));
14.            inBees(i).x = tN(1);
15.            inBees(i).y = tN(2);
16.        elseif (inNaturalSystem(tN(1), tN(2)).cnt==1) & (rand(1,1)>0.5)
17.            fprintf('\n Bee picks up when 1 in current\n');
18.            inBees(i).has = inNaturalSystem(tN(1), tN(2)).objects(1);
19.            inBees(i).x = tN(1);
20.            inBees(i).x = tN(1);
21.            inBees(i).y = tN(2);
22.        elseif inNaturalSystem(tN(1), tN(2)).cnt > 2
23.            fprintf('\n Bee picks up when more than 2 in current\n');
24.            mat2str(inNaturalSystem(tN(1), tN(2)).objects);
25.            fprintf('\n%s\n', mat2str(sample(inNaturalSystem(tN(1), tN(2)).objects)));
26.            inBees(i).has = inNaturalSystem(tN(1), tN(2)).objects(getWorst(inNaturalSystem(tN(1), tN(2)).objects, sample));
27.            fprintf(' Bee chosen: %s\n', mat2str(sample(inBees(i).has)));
28.            inBees(i).src = tN;
29.            inBees(i).x = tN(1);
30.            inBees(i).y = tN(2);
31.        end;
32.    end;
33. end;
34. end;
35.
36. outNaturalSystem = inNaturalSystem;
37. outBees = inBees;
```

And at the end, the results are returned (lines 36, 37).

Traditionally, in the unit beesTraveling.m, the start function beesTraveling is defined (line 1). Input and output parameters of this function are like the parameters of the previously described function beesMoving.

The moving cycle of each agent starts (line 3). If an agent has an object for transporting (line 4) then it tries to find a cell for transported object redundancy (lines 5-42).

At first, a random cell among the cells with objects is chosen (lines 5-7). Then, checking of the chosen cell (line 8) and checking that the chosen cell does not have an object-like agent transported (line 11) are carried out. And then cases described in Section 8.3 are implemented.

```
1. function [outNaturalSystem, outBees] = beesTraveling(inNaturalSystem, inBees, sample, idxHaveObjects)
2.
3. for i=1:size(inBees,2)
4.     if (inBees(i).has ~= -1)
5.         idxTN = round(rand(1,1)*(size(idxHaveObjects,2)-1))+1;
6.         tN(1,1) = idxHaveObjects(idxTN).x;
7.         tN(1,2) = idxHaveObjects(idxTN).y;
8.         if ((length(find(tN>0))==2) & (length(find(tN<=size(inNaturalSystem,2)))==2))
9.             fprintf('\n current Pos: (%d, %d) and has =%s: current agent has =%d \n', tN(1,1), tN(1,2), mat2str(inNaturalSystem(tN(1,1), tN(1,2)).objects), inBees(i).has);
10.            %check the position tN
11.            if ((isempty(find(inNaturalSystem(tN(1,1), tN(1,2)).objects==inBees(i).has))))
```

Case 1 (line 12) is implemented in lines 13-17:

```
12.                if (rand(1,1)>0.5) & (inNaturalSystem(tN(1), tN(2)).cnt ==1)
13.                    fprintf('\n_ one in dst____\n');
14.                    inBees(i).x = tN(1);
15.                    inBees(i).y = tN(2);
16.                    inNaturalSystem(tN(1,1), tN(1,2)).objects = [inNaturalSystem(tN(1,1), tN(1,2)).objects, inBees(i).has];
17.                    inNaturalSystem(tN(1,1), tN(1,2)).cnt = inNaturalSystem(tN(1,1), tN(1,2)).cnt + 1;
```

Then, if case 1 is not carried out, conditions for case 2 are checked (line 18). On this basis, the calculated conditions for the transported object (line 20, 21) and information about the objects in the chosen cell (line 22),
