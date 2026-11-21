![](bbox=[0.16, 0.09, 0.83, 0.46])

**Figure 6.2** Schematic for the Try (first-order meta-algorithmic) pattern. The “Try” pattern is a parallel—that is, simultaneous attempt of all possible “tries”—instantiation of the Sequential Try pattern

The system facts and considerations for the Try pattern are given in Table 6.4. The primary difference from the related Sequential Try pattern is the full parallelism by design of the Try pattern.

# ## 6.2.2 Constrained Substitute

The second first-order meta-algorithmic pattern is the Constrained Substitute pattern, which allows the choice of a suitable reduced-expense (in terms of cost, processing time, bandwidth, a combination thereof, or other metric) algorithm, engine, or system to—effectively—replace a higher-expense approach. The Constrained Substitute pattern is applicable when there are a set of competing intelligence generators that are each, independently, capable of performing a specific task. In addition, some of these generators are preferable to others based on constraints such as resources (processing, storage, etc.), licensing and other costs, and/or digital rights.

One of the principal tenets of meta-algorithmic systems is that relatively simple “lightweight” systems, alone or in combination with other systems, can perform a function with similar accuracy, robustness, and so on, as a more expensive and/or extensive “heavyweight” system. The “lightweight” system consumes less system resources (memory or execution cycles) or provides a simplified analysis for a different purpose. At run-time, if the system is not constrained, then the heavyweight system is used. However, if the one or more constraints hold