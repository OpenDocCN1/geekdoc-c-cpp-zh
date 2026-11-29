# Figure 5. The test model of the class account

![](bbox=[0.3, 0.16, 0.7, 0.43])

```
t10=Deposit(X) {500<=X<1000}, t11=Deposit(X) {X=500}, t12=Deposit(X) {X>500}, t13=Deposit(X) {b<X=1000}, t14=Deposit(X) {b<X=1000}, t15=Deposit(X) {X<0}, t16=Withdraw(Y) {b=Y=0}, t17=Withdraw(Y) {0<b<Y<500}, t18=Withdraw(Y) {Y=500}, t19=Withdraw(Y) {b<Y=500}, t20=Withdraw(Y) {0<b<Y=500}, t21=Withdraw(Y) {b<Y=0}, t22=Withdraw(Y) {0<Y<500}, t23=Withdraw(Y) {Y=500}, t24=Withdraw(Y) {500<=Y<1000}, t25=Withdraw(Y) {Y=1000}, t26=Withdraw(Y) {b<Y=1000}, t27=Withdraw(Y) {500<=b<Y=1000}, t28=Withdraw(Y) {b=Y=500}, t29=Withdraw(Y) {0<b<Y<500}, t30=Withdraw(Y) {b=Y=0}, t31=GetBalance(), t32=GetBalance(), t33=GetBalance(), t34=GetBalance(), t35=GetBalance(), t36=GetBalance(), t37=Charge() {510<b<1000}, t38=Charge() {b=510}, t39=Charge() {500<b<510}, t40=Charge() {b=500}, t41=Charge() {20<b<500}, t42=Charge() {b<=20}.
```

observable contexts (Bernot, Gaudel, & Marre, 1991; Gaudel, 1995). Our test model can be turned into a complete finite-state machine by adding error states, error transitions, undefined states, and undefined transitions.

# PARTITION OF INPUT-SPACE

Input space of each method is also required to partition when we partition the state space of the class. The input space is the sets of values for the input parameters of the method. A valid input space for a method is the subset of the input space satisfying the pre-condition of the method. The input space of a method can be partitioned at least into two sub-domains, whether valid or invalid values. Test data can then be drawn from each sub-domain (Chen & Yu, 2002).

During partition analysis, we need to distinguish four kinds of methods: (such as deposit (Amount X) and withdraw (Amount Y)), observers (such as GetBalance()), constructors (such as Account ()), and destructors. We need to unfold the complex denotations by introducing

While considering the partitioning the input spaces of methods it becomes important to consider the type of each input variable. In above discussed example of class account, the input space of deposit (Amount X) or withdraw (Amount Y) the type of input is amount. The pre-condition of deposit (Amount X) will give its valid input space