![](bbox=[0.302, 0.062, 0.697, 0.343])

FIGURE 24.1: This figure shows a graphical representation of the meaning of O. The solid line represents g(n), which would be a measure of the amount of computation done for an input size n. The dotted line is a function, c x f(n) where we want to say that g(n) is O(f(n)). This plot labels a position m, above which the dotted curve is always above the solid curve.

# 24.4 O(1) Requirement

The fact that the stack and queue are so very simple allows us to place a strong limit on the methods that we put into them. We are going to require that all methods we put into our implementations be O(1). To understand why we want such a stringent limit, consider what would happen to the speed of a full program if a stack or queue grew to having n elements. In order to get there, and then make that useful, you have to have at least O(n) calls to both the adding and removing methods. Combine the fact that orders can be multiplied with a slower implementation that is O(n) and we would get whole program performance that is O(n^2). This is prohibitively expensive for many applications.

The requirement of O(1) performance will only be for the amortized cost. This is to say that we are willing to have an occasional call take longer and scale with the size of the data structure as long as this happens infrequently enough that it averages to a constant cost per call. For example, we can accept a call with an O(n) cost as long as it happens only once every O(n) times.

For most ADTs, it is not possible to impose such a strict performance requirement. It is only the simplicity of the stack and the queue that make this possible. For others we will have to accept O(n) behavior for some of the operations or we will be happy when we can make the most expensive operation have a cost of O(log n).