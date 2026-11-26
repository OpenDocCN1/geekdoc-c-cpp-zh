

the solution and then invert the equation to determine what inputs were necessary to create it. Other approaches suggested by Salari and Knupp [148], include trend tests (varying the input parameters and checking the overall pattern), symmetry tests (e.g. changing the order of inputs and checking that the results are the same) and comparison tests (using pseudo-oracles).

Our iterative hypothesis testing technique repeatedly refines a set of hypotheses using random testing to search for discrepancies in the output. Random testing is a straightforward and inexpensive software testing technique [125]. It can generate a large number of input values in a short amount of time, then verify the results using automatic tests of our hypotheses. Despite its simplicity, random testing is often an efficient technique [118] and it can sometimes be more effective than advanced tools for software testing [149]. Our iterative hypothesis testing technique is therefore straightforward to use and it has the ability to reveal useful properties that help us to improve our tests. We evaluate our technique by applying it to an epidemiological SEIR model.

## 3.4.1 基础 SEIR 模型

While there are many different approaches to the modelling of disease, it is common for models to track the hosts of a pathogen through several exclusive compartments. The model we are investigating in this chapter is an SEIR model (see Figure 3.4). This means it includes the following compartments: Susceptible (not infected), Exposed (infected but neither infectious or showing symptoms), Infectious (infectious and showing symptoms) and Removed (no longer infectious, because they are dead or recovered). Hosts may start off susceptible (S), but when they are exposed (E) to infectious hosts, they enter into a latent period before being infectious (I) themselves; later the infectious hosts are removed (R) from the population and cannot infect any other host.

Equation 3.1 presents the differential equations for each compartment in the SEIR model. The rates at which host move between compartments depends upon the choice of parameters (\(\beta\), \(\gamma\) and \(\mu\)) and the amount of host already in each compartment. The SEIR model we are testing in this section

![](img/4b15c73ed864041fd1601b6ff3807ae0_102_0.png)

Figure 3.4: SEIR 模型示意图。

![](img/4b15c73ed864041fd1601b6ff3807ae0_103_0.png)

Figure 3.5: 典型的 SEIR 图表。

is a continuous-time continuous-host non-spatial deterministic model. A typical example of the graph for a single run of the SEIR model is shown in Figure 3.5. This is one of the simplest models used in epidemiology, but as we will see, implementations of this model are still challenging to test.

```
\frac{dS}{dt} = -\beta IS, \quad \frac{dE}{dt} = \beta IS - \gamma E, \quad \frac{dI}{dt} = \gamma E - \mu I, \quad \frac{dR}{dt} = \mu I. (3.1)
```

## 3.4.2 实验方法论

For each hypothesis, we ran 100 random tests. A random test consists of a single run of the model with a particular set of parameters, after which the outputs are compared with an automated unit test representing a particular hypothesis. Each run of the model spans 50 time units and the state of the model is recorded every 0.01 units. The total amount of host is fixed at 2000 and a random amount of infectious host (I) is selected for each test (up to half the total amount); the remaining host is placed into the susceptible (S) compartment (the amount in E and R is set to zero). This arrangement was chosen to represent the conditions under which new infectious material enters the population. Values for \(\gamma\) and \(\mu\) were selected at random within the range 0 to 1, whereas \(\beta\) values were selected up to the reciprocal of the total amount of host (i.e. between 0 and 1/N). \(\beta\) needs to be sampled over a different range because it is multiplied by both S and I (see Equation 3.1). If we cannot find any discrepancies at first, we then increase the number of test cases that are applied and we also consider boundary conditions (such as setting \(\beta\) to 0).

## 3.4.3 初始假设

The initial hypotheses can be divided into three broad categories: sanity checks represent output results our intuition tells us should never happen; metaphorical relations describe what we expect to happen if parameter values are modified; finally, mathematical derivations use analytically calculable results for part of the model. These hypotheses were constructed in consultation with epidemiological modellers. However, they should not be considered the final set of tests these modellers would develop if given enough time, rather they represent some first thoughts on how the model should behave.

### 3.4.3.1 健全性检查

### 瞬时状态测试

- **H1: 任何隔室都不应包含负数量的宿主**

  It is biologically impossible for a compartment to contain a negative amount of host. Yet, there is no mathematical or computational reason why values in the equations have to be positive. We therefore need to check the amount of host in the Susceptible (S), Exposed (E), Infectious (I) and Removed (R) compartments is at least zero in every time step.

- **H2: 每个时间步的宿主总量不应不同**

  Our model assumes a closed population, i.e. there are no births, deaths or migration. Although host may move from one compartment to another, it should never leave the model, nor should any new host enter it. We therefore need to check that the amount of host in the compartments (S, E, I and R) adds up to the same total at every time step.

### 时间序列测试

- **H3: 易感宿主（S）的数量永远不应增加**

  In the SEIR model, host leaves the S compartment upon exposure to host from the I compartment. However, there is no once host has become infected for it to return to being susceptible. The S curve should therefore be monotonically decreasing and under no circumstances should the amount of susceptible host ever increase.

- **H4: 移除宿主（R）的数量永远不应减少**

  Once host in the SEIR model enter the R compartment, it never leaves. It is not possible for removed host to recover and become susceptible again. The R curve should therefore be monotonically increasing and the amount of removed host should never decrease.

- **H5: 暴露宿主（E）的峰值不应出现在传染宿主（I）峰值之后**

  Host in the SEIR model enters the E compartment before it reaches the I compartment. Since exposed host is not infectious, it simply acts as a buffer for the I compartment. We should therefore expect the E compartment will reach its peak before the I one.

### 3.4.3.2 变态关系

- **H6: 提高感染率（\(\beta\)）应增加 E 的峰值**

  The infection rate parameter (\(\beta\)) determines how quickly host move from the S to the E compartment. If the rate at which host leaves the E compartment (\(\gamma\)) is kept the same, increasing \(\beta\) should lead to a greater build up of host and hence a higher peak in E.

- **H7: 提高潜伏率（\(\gamma\)）应缩短到 I 峰值的时间**

  The latent rate parameter (\(\gamma\)) determines how quickly host move from E to I. Assuming all other parameters remain the same, increasing \(\gamma\) should reduce the time taken by host to move from S through E to I, hence allowing the peak of I to occur more quickly.

- **H8: 提高 \(\mu\) 应增加 S 中最终的宿主数量**

  The removal rate parameter (\(\mu\)) determines how quickly host move from I to R. This in turn influences the rate at which host leaves S, as there are fewer host in I to infect them. We can therefore expect that more host will remain susceptible if \(\mu\) is increased.

- **H9: 提高 \(\beta\) 应减少 S 中最终的宿主数量**

  The other parameter determining the amount of host that remains susceptible is \(\beta\). Since it controls the rate at which host leave S, it makes more host infectious and increases the infection pressure on S. Together, \(\beta/\mu\) is known as the basic reproduction number (\(R_0\)).

- **H10: 增加易感宿主（\(S_0\)）的数量应增加 I 的峰值**

  Apart from the parameters described previously (\(\beta\), \(\gamma\) and \(\mu\)), it is also possible to affect the progress of the I curve by altering the starting conditions. Increasing \(S_0\) provides a greater number of host to become infected, so we can expect the peak of I to be higher.

