# Figure 4. The state-space partition of class account

![](bbox=[0.17, 0.18, 0.43, 0.32])

type (Heffter, 1997). The invariant condition for the Account class is defined by invariant clause. This invariant says here that balance must be non-negative in any state of Account object. The method clause declares syntax for each method. The required clause is used to state a predicate that follows from the precondition. The ensured clause follows the post-conditions of the method. The names pre-operation and post-operation denote the value of the respective attribute before and after calling the method respectively.

# CLASS STATE SPACE PARTITION

Partition analysis, that assists in program testing by incorporating information from both a formal specification and an implementation of procedures (Richardson & Clarke, 1981). We will improve this strategy so that it can be applied in class-level testing with formal specifications. Depending upon the values of attributes a class object may acquire various states. All such states form state space (VanderBrug & Minker, 1975) of a class. In our approach, the state space of a class will be partitioned into sub states. For each sub state, the input space of each method will be partitioned into sub-domains. Partition testing or sub domain testing comprises a broad class of software testing methods that call for dividing a program's input domain into sub domains and then selecting a small number of tests (usually one) from each of them (Weyuker & Jeng, 1991).

Here, we first consider the partition analysis of state space. Depending upon the valid values of attributes of a class it will have a certain set of states which is called its state space. Since the state space of a class may be very large, making it difficult to test all the states. We can subdivide it into some finite number of substates. For the purpose of testing, these substates will have similar behavior.

Let us consider the class account. The state space of this class is partitioned into following substates: the balance is less than 1000 and the balance is greater than 1,000.

No further partitioning is necessary in this simple example. It is assumed that an object behaves uniformly in each substate. The test model in this example class is a finite-state machine, which describes the state-dependent behaviors of individual objects of the class. The test model will have a set of states and a set of transitions among the states. Each state is obtained through the state-space partition of the class. Each transition between the states consists of a method, which changes the value of an object from the source state to the target state of the transition, and a guard predicate derived from the pre-condition of the method. Also there are two special states: initial and final states. The former represents the state before an object is created and the latter represents the state after an object is destroyed. The test model of class Account is shown in Figure 5. There are seven states:

+   S0 = (unborn), S1 = {b < 0}, S2 = {0 < b < 500}, S3 = {b = 500}, S4 = {500 < b < 1000}, S5 = {b = 1000}, S6 = {b > 1000}.

Where S0 is initial state and b denotes the attribute Balance. The transitions are:

+   t0=Account(), t1=Deposit(X) {0<X<500}, t2=Deposit(X) {X=500}, t3=Deposit(X) {500<X<1000}, t4=Deposit(X) {X=1000}, t5=Deposit(X) {X>1000}, t6=Deposit(X) {b+X=500}, t7=Deposit(X) {500<b+X<1000}, t8=Deposit(X) {b+X=1000}, t9=Deposit(X) {b+X>1000},