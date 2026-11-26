
selected parts out of peaks. These randomly selected parts were used so that the network can learn to recognize what is or what is not a search pattern (peak). All patterns were normalized to the square of a bitmap of the edge of size a = 10. The effort is always to choose the size of training set as small as possible, because especially backpropagation networks increase their computational complexity with the size of a training set.

![](img/0d4685a922a097ef5678003d775e0a5f_631_0.png)

Fig. 10. Graphic representation of learning patterns (S vectors) that have been made by selection from training data set. The first three patterns represent peaks. Next four patterns are representatives of non-peak “not-interested” segments of values

| No. | S | T |
|---|---|---|
| 0 | -----+ -----++ -----+++ -----++++ -----+++++ -----++++ -----++++ -----+++++ -----++++ -----+++++ | -+ |
| 1 | -----+ -----+ -----+ -----++ -----++ -----++++ -----++++ -----++++ -----++++ -----++++ | -+ |
| 2 | -----+ -----+ -----+ -----++ -----++ -----++++ -----++++ -----++++ -----++++ -----++++ | -+ |
| 3 | -----+ -----+ -----+ -----+ -----+ -----+ -----+ -----+ -----+ -----++++ | +- |
| 4 | -----+ -----+ -----+ -----+ -----+ -----+ -----+ -----+ -----+ -----++++ | +- |
| 5 | -----+ -----+ -----++ -----++ -----++ -----++++ -----++++ -----++++ -----++++ -----++++ | -+ |
| 6 | -----+ -----+ -----+ -----+ -----+ -----+ -----++ -----+++ -----++++ -----+++++ | -+ |

Table 1. Vectors T and S from the learning pattern set. Values of ‘-1’ are written using the character ‘-’ and values of ‘+1’ are written using the character ‘+’ because of better clarity

![](img/0d4685a922a097ef5678003d775e0a5f_632_0.png)

Fig. 11. Graphic representation of test patterns (S vectors) that have been made by selection from the test data set. The first pattern represents the peak. Next four patterns are representatives of non-peak “not-interested” segments of values

| No. | S | T |
|---|---|---|
| 0 | -+-+-+-+- +++++++++ -+-+-+-+- +++++++++ -++++++++ | -+ |
| 1 | --------- --------- --------- +++++++++ +++++++++ | +- |
| 2 | --------- --------- --------- ------+-+- +++++++++ | +- |
| 3 | --------- --------- --------- -+-+-+-+- +++++++++ | +- |
| 4 | --------- --------- --------- --------- +++++++++ | +- |

Table 2. Vectors T and S from the test pattern set. The character of ‘-1’ are written using the character ‘-’ and values of ‘+1’ are written using the character ‘+’ because of better clarity

Two types of classifiers: Backpropagation and classifier based on Hebb learning were used in our experimental part. Both used networks classified input patterns into two classes. Backpropagation network was adapted according the training set (Fig. 10, Tab. 1) in 7 cycles. After its adaptation, the network was able to also correctly classify all five patterns from the test set (Fig. 11, Tab. 2), e.g. the network was able to correctly identify the peak and “uninteresting” data segments too. Other experiments gave similar results too.

## Backpropagation network configuration:

| Number of input neurons: | 100 |
|---|---|
| Number of output neurons: | 2 |
| Number of hidden layers: | 1 |
| Number of hidden neurons: | 3 |
| α - learning parameter: | 0.4 |
| Weight initialization algorithm: | Nguyen-Widrow |
| Weight initialization range: | (-0.5; +0.5) |
| Type of I/O values: | bipolar |

Hebb network in its basic configuration was not able to adapt given training set (Fig. 10, Tab. 1), therefore we used modified version of the network removing useless components from input vectors (Kocian & Volná & Janošek & Kotyrba, 2011). Then, the modified Hebb network was able to adapt all training patterns (Fig. 12) and in addition to that the network correctly classified all the patterns from the test set (Fig. 11, Tab. 2), e.g. the network was able to correctly identify the peak and "uninteresting" data segments too. Other experiments gave similar results too.

## Hebbian-learning-based-classifier configuration:

| Number of input neurons: | 100 |
| --- | --- |
| Number of output neurons: | 2 |
| Type of I/O values: | bipolar |

![](img/0d4685a922a097ef5678003d775e0a5f_633_0.png)

Fig. 12. Learning patterns from Fig. 10 with uncovered redundant components (gray colour). The redundant components prevented the Hebbian-learning-based-classifier in its default variant to learn patterns properly. So the modified variant had to be used

## 4.2 Pattern recognition via analytic programming

As an evolutionary algorithm used in our experimental work was differential evolution (DE). DE is a population-based optimization method that works on real-number-coded individuals (Price, 1999). For each individual \(\vec{x}_{i,G}\) in the current generation (G), DE generates a new trial individual \(\vec{x}'_{i,G}\) by adding the weighted difference between two randomly selected individuals \(\vec{x}_{r2,G}\) and \(\vec{x}_{r3,G}\) to a randomly selected third individual \(\vec{x}_{r1,G}\). The resulting individual \(\vec{x}'_{i,G}\) is crossed-over with the original individual \(\vec{x}_{i,G}\). The fitness of the resulting individual, referred to as a perturbed vector \(\vec{u}_{i,G+1}\), is then compared with the fitness of \(\vec{x}_{i,G}\). If the fitness of \(\vec{u}_{i,G+1}\) is greater than the fitness of \(\vec{x}_{i,G}\), then \(\vec{x}_{i,G}\) is replaced with \(\vec{u}_{i,G+1}\), otherwise \(\vec{x}_{i,G}\) remains in the population as \(\vec{x}_{i,G+1}\). DE is quite robust, fast, and effective, with global optimization ability. It does not require the objective function to be differentiable, and it works well even with noisy and time-dependent objective functions. The technique for the solving of this problem by means of analytic programming was inspired in neural networks. The method in this case study used input values and future output values – similarly as training set for the neural network and the whole structure which transfer input to output was synthesized by analytic programming. The final solution of the analytic programming is based on evolutionary process which selects only the required components from the basic sets of operators (Fig. 6 and Fig. 7). Fig. 13 shows analytic programming experimental result for exact modelling during training phase.

![](img/0d4685a922a097ef5678003d775e0a5f_634_0.png)

Fig. 13. Analytic programming experimental result for exact modelling during training phase. Red colour represents original data from training set (Fig. 8), while green colour represents modelling data using formula (6)

The resulting formula, which calculates the output value xn was developed using AP (6):

```
x_n = 85.999 · e^(17.1902 · x_{n-1})^(0.00008 · n - 2) (6)
```

Analytic programming experimental results are shown in Fig. 14. Equation (6) also represents the behaviour of training set so that the given pattern was also successfully identified in the test set (Fig. 9). Other experiments gave similar results too. The operators used in GFS were (see Fig. 7): +, -, /, *, Sin, Cos, K, xn-1 to xn-4, exp, power. As the main algorithm for AP and also for constants estimation in meta-evolutionary process differential evolution was used. The final solution of the analytic programming is based on evolutionary process which selects only the required components from the basic sets of operators. In this case, not all components have to be selected as can be seen in one of solutions presented in (6).

![](img/0d4685a922a097ef5678003d775e0a5f_635_0.png)

Fig. 14. Analytic programming experimental result. Red colour represents original data from test set (Fig. 9), while green colour represents modelling data using formula (6)

## 5. Conclusion

In this chapter, a short introduction into the field of pattern recognition using system adaptation, which is represented via time series, has been given. Two possible approaches were used from the framework of softcomputing methods. The first approach was based on analytic programming and the second one was based on artificial neural networks. Both types of used neural networks (e.g. Hebb and backpropagation networks) as well as analytic programming demonstrated ability to manage to learn and recognize given patterns in time series, which represents our system behaviour. Our experimental results suggest that for the given class of tasks can be acceptable simple classifiers (we tested the simplest type of Hebb learning). The advantage of simple neural networks is very easy implementation and quick adaptation. Easy implementation allows to realize them at low-performance computers (PLC) and their fast adaptation facilitates the process of testing and finding the appropriate type of network for the given application.

The method of analytic programming described here is universal (from point of view of used evolutionary algorithm), relatively simple, easy to implement and easy to use. Analytic programming can be regarded as an equivalent of genetic programming in program synthesis and new universal method, which can be used by arbitrary evolutionary algorithm. AP is also independent of computer platform (PC, Apple, ...) and operation system (Windows, Linux, Mac OS... ) because analytic programming can be realized for example in the Mathematica® environment or in other computer languages. It allows manipulation with symbolic terms and final programs are synthesised by AP of mapping, therefore main benefit of analytic programming is the fact that symbolic regression can be done by arbitrary evolutionary algorithm, as was proved by comparative study.
