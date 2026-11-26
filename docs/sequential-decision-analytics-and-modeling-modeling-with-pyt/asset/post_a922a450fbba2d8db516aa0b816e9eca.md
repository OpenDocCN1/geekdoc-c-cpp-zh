
We write the evolution of the state variables \( S_t \) using our transition function as

\( S_{t+1} = S^M(S_t, x_t, W_{t+1}), \)

where \( S^M(\cdot) \) is known as the state (or system) transition model (hence the \( M \) in the superscript). The transition function describes how every element of the state variable changes given the decisions \( x_t \) and exogenous information \( W_{t+1} \). In complex problems, the transition function may require thousands of lines of code to implement.

- The objective function - This captures the performance metrics we use to evaluate our performance, and provides the basis for searching over policies. We let

\( C(S_t, x_t) = \quad \text{the contribution (if maximizing) or cost (if minimizing) of decision } x_t \text{ which may depend on the information in } S_t. \)

Our objective is to find the best policy \( X^\pi(S_t) \) to optimize some metric such as:

- Maximize the expected sum of contributions over some horizon.
- Maximize the expected performance of a final design that we learned over a number of experiments or observations.
- Minimize the risk associated with a final design.

Our most common way of writing the objective function is

\( \max_{\pi} \mathbb{E} \left\{ \sum_{t=0}^T C(S_t, X^\pi(S_t)) | S_0 \right\}, \quad (1.4) \)

where "E" is called the *expectation operator* which means it is taking an average over anything random, which might include uncertain information in the initial state \( S_0 \), as well as the exogenous information process \( W_1, \dots, W_T \). It is standard to write the expectation operator, but we can never actually compute it.

The transition from the real problem (guided by the narrative) to the elements of the mathematical model is perhaps the most difficult step, as it often involves soliciting information from a non-technical source.

We note that we have presented the entire model without specifying how we make decisions, which is represented by the policy \(X^\pi(S_t)\). We call this "model first, then solve" and it represents a major departure from the vast literature that deals with sequential decision problems. It is hard to communicate how important it is to approach sequential decision problems in this way.

### Step 4. The uncertainty model

This is how we model the different types of uncertainty. There are two ways of introducing uncertainty into our model: 1) Through the initial state \(S_0\) which might specify a probability distribution for uncertain parameters such as how a patient might respond to a drug or how the market might respond to price, and 2) through the exogenous information process \(W_1, ..., W_T\).

We have three ways of modeling the exogenous information process:

- Create a mathematical model of \(W_1, W_2, ..., W_T\).
- Use observations from history, such as past prices, sales, or weather events.
- Run the system in the field, observing \(W_t\) as they happen.

### Step 5. Designing policies

Policies are functions, so we have to search for the best function. We do this by identifying two core strategies for designing policies:

- Search over a family of functions to find the one that works best, on average, over time.
- Create a policy by estimating the immediate cost or contribution of a decision $x_t$, plus an approximation of future costs or contributions, and then finding the choice $x_t$ that optimizes the sum of current and future costs or contributions. Google Maps decides whether to turn left or right by optimizing over the time required to traverse the next link in the network plus the remaining time to get to the destination. An inventory decision might optimize over the cost of an order plus the estimated value of holding a certain amount of inventory moving forward.

### Step 6. Evaluating policies

Finding the best policy means evaluating policies to determine which is best. Most often we assume policies can be evaluated in a simulator, but simulators can be complex and difficult to build, and are still subject to modeling approximations. For this reason, the vast majority of practical problems encountered in practice tend to involve testing in the field, which introduces its own set of issues.

The only way to become comfortable with a mathematical model is to see it illustrated using a familiar example. We start with a universal problem that we all encounter in everyday life: managing inventories.

## 1.3 Some inventory problems

We are going to illustrate our modeling framework using two variations of a classic inventory problem, which is widely used as an application for illustrating certain methods for solving sequential decision problems. We start with a simple inventory example that gets across the core elements of our modeling framework, but allows us to ignore many of the complexities that we will be exploring in the remainder of the book. Then, we are going to transition to a slightly more complicated inventory problem that will allow us to illustrate some modeling principles. Throughout the book, we are also going to use the idea of starting with a basic version of a problem, and then introduce extensions that hint at the types of complications that can arise in real applications.

### 1.3.1 A simple inventory problem

One of the most familiar sequential decision problems that we all experience each time we visit a store is an inventory problem. We are going to use a simple version of this problem to illustrate the six steps of our modeling process that we introduced above:

### Step 1. Narrative

A pizza restaurant has to decide how many pounds of sausage to order from its food distributor. The restaurant has to make the decision at the end of day $t$, communicate the order which then arrives the following morning to meet tomorrow’s orders. If there is sausage left over, it can be held to the following day. The cost of the sausage, and the price that it will be sold for the next day, is known in advance, but the demand is not.

### Step 2. The core elements of the problem are:

- Metrics - We want to maximize profits given by the sales of sausage minus the cost of purchasing the sausage.
- Decisions - We have to decide how much to order at the end of one day, arriving at the beginning of the next.
- Sources of uncertainty - The only source of uncertainty in this simple model is the demand for sausage the next day.

### Step 3. The mathematical model

This consists of five elements.

- 1) The state variable \( S_t \) - We distinguish between the initial state variable \( S_0 \), and the dynamic state variable \( S_t \) for \( t > 0 \). The initial state variable \( S_0 \) consists of fixed parameters and initial values of variables that change over time, giving us

\( S_0 = (p, c, \bar{D}, \sigma^D), \)

where \( p \) is the price we are paid for sausage, \( c \) is the purchase cost, and \( (\bar{D}, \sigma^D) \) is the mean and standard deviation of the demand which we assume is known from history. In more complex problems, there can be vast numbers of static parameters (such as the travel times over every link in a network) that are important, but which are not changing over time. We exclude these from the dynamic state variable which needs to be as compact as possible.

The dynamic state variable $S_t$ is our inventory which we are going to call $R_t^{inv}$. For now, this is the only element of the dynamic state variable, so

$S_t = R_t^{inv}$.

Later we are going to introduce additional elements to our state variable.

- 2) The decision variable $x_t$ is how much we order at time $t$, which we assume (for now) arrives right away. We make our decisions with a policy $X^\pi(S_t)$ which we design later.

- 3) The exogenous information is the random demand for our product which we are going to denote $\hat{D}_{t+1}$, so $W_{t+1} = \hat{D}_{t+1}$.

- 4) Our transition function captures how the inventory $R_t$ evolves over time, which is given by

$R_{t+1}^{inv} = \max\{0, R_t^{inv} + x_t - \hat{D}_{t+1}\}.$ (1.5)

- 5) Our objective function. For our inventory problem, it is most natural to compute the contribution including the purchase cost of product $x_t$ and the revenue from satisfying the demand $\hat{D}_{t+1}$, which means that our single-period contribution function would be written

$C(S_t, x_t, \hat{D}_{t+1}) = -cx_t + p \min\{R_t + x_t, \hat{D}_{t+1}\},$

where $x_t = X^\pi(S_t)$. Given a sequence of demands $\hat{D}_1, \dots, \hat{D}_T$, the value of a policy $\hat{F}^\pi$ would be

$\hat{F}^\pi = \sum_{t=0}^T C(S_t, X^\pi(S_t), \hat{D}_{t+1}).$

Our profits $\hat{F}^\pi$ are random because it depends on a particular sequence of random demands $\hat{D}_1, \dots, \hat{D}_T$. Finally we average
