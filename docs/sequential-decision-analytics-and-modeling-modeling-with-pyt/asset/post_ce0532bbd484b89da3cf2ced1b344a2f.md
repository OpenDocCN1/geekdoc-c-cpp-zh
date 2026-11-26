
Each chapter closes with a series of exercises divided into three categories:

- Review questions - These are simple questions that can be used to reinforce a basic understanding from reading the chapter.
- Problem solving questions - These introduce modeling challenges that require problem solving skills.
- Programming questions - Most chapters have programming exercises that draw on a set of Python modules which can be downloaded from the github directory. Some of these questions require making programming modifications to the Python code.

## 1.2 The modeling process

Modeling is an art, but it is art guided by a mathematical framework that ensures that we get a well-defined problem that we can put on the computer and solve. This can be viewed as building a bridge from a messy, poorly defined real-world problem to something with the clarity a computer can understand, even if your end goal is not to put it on the computer.

In this section, we are going to provide a very compact version of our modeling framework. In Section 1.3, we are going to illustrate the framework, initially using a very simple inventory problem (in Section 1.3.1) but then introducing some modest extensions (in Section 1.3.2). After presenting these examples, we are going to return in Section 1.4 to a more detailed summary of our modeling framework.

### 1.2.1 A compact presentation of a dynamic model

We begin by observing that we can model any sequential decision problem using the sequence

```
(S_0, x_0, W_1, S_1, x_1, W_2, ..., S_t, x_t, W_{t+1}, ..., S_T),
```

where:

1 https://tinyurl.com/sdagithub

- $S_t$ is the state variables that captures what we know at time $t$. It is best to think of $S_t$ as the state of information or, more generally, the state of knowledge, at time $t$. State variables can capture the vaccines in inventory, the location of a car, weather forecasts, and beliefs about how the market will respond to price.

- $x_t$ represents decision variables which capture the elements that we control, such as whether to sell a house, the path through a network, the choice of drug for a treatment, the price at which to sell a product, or the assignment which trucks should move different loads of freight.

- $W_{t+1}$ is the information that arrives after we make the decision $x_t$, which might be the final selling price of a house, the travel times through a network, how a patient responds to a drug, the sales of a product at a price, and the loads of freight called in after we make initial assignments. We view the information in $W_{t+1}$ as coming from outside of our system, which means it is outside of our control. For this reason, we refer to it as *exogenous information*.

The decision $x_t$ is determined by some method that we refer to as a *policy*, which we denote $X^\pi(S_t)$. We assume we have a *transition function* that takes as input the state $S_t$, decision $x_t$, and the exogenous information $W_{t+1}$ and gives us the updated state $S_{t+1}$. We incur a contribution (or cost) $C(S_t, x_t)$ when we make the decision $x_t = X^\pi(S_t)$ given the information in state $S_t$. Our goal is to find the policy that maximizes some objective that depends on the contributions $C(S_t, x_t)$ where $x_t = X^\pi(S_t)$.

There are many applications where it is more natural to index decisions using a counter $n$. In this case we would write

$(S^0, x^0, W^1, S^1, x^1, W^2, \dots, S^n, x^n, W^{n+1}, \dots, S^N)$.

Here, $n$ might be the $n^{th}$ experiment, the $n^{th}$ arrival of a customer, or the $n^{th}$ iteration of an algorithm.

Finally, there are settings where we use both, as in $(S_t^n, x_t^n, W_{t+1}^n)$ to capture, for example, decisions in the $n^{th}$ week at hour $t$.

This is a very compact description of a sequential decision problem. We next describe a set of steps to follow in the modeling process.

### 1.2.2 A six-step modeling process

It is possible to divide the entire modeling process into six steps (for our purposes):

- Step 1. The narrative - This will be a plain English description of the problem. The narrative will not provide all the information needed to create a mathematical model; rather, it is a first step that should give the modeler the big picture without getting lost in notation.

- Step 2. Identifying the core elements of the problem, with special emphasis on three dimensions of any sequential decision problem. These elements are described without using mathematics:

- What metrics are we trying to impact? Individual fields (such as supply chain management, health, energy, finance) will each be characterized by a number of metrics that might be described using terms such as costs, revenues, profits, rewards, gains, losses, performance and risk.

- What decisions are being made? Identifying decisions is quite easy for many problems such as computer games, but if we address a complex problem such as responding to a public health crisis, reducing the carbon footprint, or managing a supply chain, then identifying all the decisions can be quite challenging.

- What are the different sources of uncertainty? What are we uncertain about before we start? What information arrives exogenously over time (that is, arrives after we make a decision)? Table 1.2 illustrates different sources of uncertainty for a model of the distribution of COVID-19 vaccines (see Powell, 2022, Chapter 10, for a presentation of 12 classes of uncertainty).

Table 1.2: Illustration of different types of uncertainty arising in the vaccination response to the COVID-19 pandemic (adapted from Powell, 2022).

| Type of uncertainty | Description |
| :--- | :--- |
| Observational errors | Observing people with symptoms Errors classifying people with symptoms as having COVID-19 |
| Exogenous uncertainty | Reports of new cases, deaths Availability of ICUs Actual production of vaccines |
| Prognostic uncertainty | Hospital admissions Future performance of vaccines Population response to vaccines |
| Inferential uncertainty | Estimates of infection rates Estimates of effectiveness of vaccines |
| Experimental uncertainty | How a drug will perform in a clinical trial Number being vaccinated |
| Model uncertainty | Uncertainty in the transmission model used for forecasting Geographical spread of infections |
| Transitional uncertainty | Additions/withdrawals to/from vaccine inventories |
| Control uncertainty | Which population groups were vaccinated Vaccines allocations |
| Implementation uncertainty | Deviations when vaccines are not given to the correct people |

**Step 3.** The mathematical model - Here we build off the first three elements from Step 2, but now we have to create a mathematical model that consists of five dimensions that apply to every sequential decision problem:

- State variables \( S_t \) - The state variable captures everything you need to know at time \( t \) to make a decision at time \( t \), compute costs and constraints, and if necessary, simulate your way to time \( t + 1 \). State variables can include information about physical resources (inventories or the location of a vehicle which enter the problem through constraints), other information (such as costs or prices which enter the objective function), and beliefs about quantities and parameters we do not know perfectly (such as forecasts or estimates of how a patient would respond to a drug).

- Decision variables \( x_t \) - These describe how we are going to design or control our system. Decisions have to satisfy constraints that we write as \( x_t \in \mathcal{X} \) where \( \mathcal{X} \) could be a set of discrete choices, or a set of linear equations. Decisions will be determined by policies that are functions (or rules) that we designate by \( X^\pi(S_t) \) that determine \( x_t \) given what is in the state variable. Policies can be very simple (buy-low, sell-high) or quite complex. The index \( \pi \) carries information about the type of function that is used to make decisions (we return to this in considerable detail later in this chapter, and throughout the book). We introduce the policy \( X^\pi(S_t) \), but defer until later designating the policy.

- Exogenous information \( W_{t+1} \) - This is new information that arrives after we make decision $x_t$ (but before we decide $x_{t+1}$) such as how much we sell after setting a price, or the time to complete the path we chose. When we make a decision at time $t$, the information in $W_{t+1}$ is unknown, so we treat it as a random variable when we are choosing $x_t$.

- The transition function \( S^M(S_t, x_t, W_{t+1}) \) - These are the equations that describe how the state variables evolve over time. For many real problems, transition functions capture all the dynamics of the problem, and can be quite complex. In some cases, we do not even know the equations, and have to depend on just the state variables that we can observe.
