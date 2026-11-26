# ## 19.9.3 Time-Critical LOD Rendering

It is often a desirable feature of a rendering system to have a constant frame rate. In fact, this is what often is referred to as “hard real-time” or time-critical rendering.. Such a system is given a specific amount of time, say 16 ms, and must complete its task (e.g., render the image) within that time. When time is up, the system has to stop processing. A hard real-time rendering system will be able to show the user more or all of the scene each frame if the objects in a scene are represented by LODs, versus drawing only a few highly detailed models in the time allotted.

Fundamental to the algorithm is the notion of a heuristic algorithm that adapts the selection of the level of detail for all visible objects in a scene to meet the requirement of constant frame rate. This algorithm is predictive in the sense that it selects the LOD of the visible objects based on desired frame rate and on which objects are visible. Such an algorithm contrasts with a *reactive* algorithm, which bases its selection on the time it took to render the previous frame.

An object is called \(O\) and is rendered at a level of detail called \(L\), which gives \((O, L)\) for each LOD of an object. Two heuristics are then defined: One heuristic estimates the cost of rendering an object at a certain level of detail: \(\text{Cost}(O, L)\). Another estimates the benefit of an object rendered at a certain level of detail: \(\text{Benefit}(O, L)\). The benefit function estimates the contribution to the image of an object at a certain LOD.

Assume the objects inside or intersecting the view frustum are called \(S\). The main idea behind the algorithm is then to optimize the selection of the LODs for the objects \(S\) using the heuristically chosen cost functions. Specifically, we want to maximize

\(\sum_S \text{Benefit}(O, L)\) (19.8)

under the constraint

\(\sum_S \text{Cost}(O, L) \le T,\) (19.9)

where \(T\) is the target frame time. In other words, we want to select the level of detail for the objects that gives us “the best image” within the desired frame rate. Next we describe how the cost and benefit functions can be estimated, and then we present an optimization algorithm for the above equations.

Both the cost function and the benefit function are hard to define so that they work under all circumstances. The cost function can be estimated by timing the rendering of a LOD several times with different viewing parameters. See Section 19.9.2 for different benefit functions. In practice, the projected area of the BV of the object may suffice as a benefit function.

Finally, we will discuss how to choose the level of detail for the objects in a scene. First, we note the following: For some viewpoints, a scene may be too complex to be able to keep up with the desired frame rate. To solve this, we can define a LOD for