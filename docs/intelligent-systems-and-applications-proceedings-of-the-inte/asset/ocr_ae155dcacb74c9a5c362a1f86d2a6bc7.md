Stench Blossom [14] is a code smell visualization tool. It focuses on providing a user interface of code smells and has no method that can automatically detect code smells. By contrast, in this work we provide code smell visualization tool as well as detection methods of code smells.

# 3 A Statistics-Based Approach to Code Smells Detection and Visualization

Figure 1 shows the system architecture of the proposed approach. Through Class LOC Parser and Method LOC Parser, the lines of code of classes and methods in a project code are obtained, respectively. Through Method Parameter Parser, the parameter number of each method is collected. Code Smell Detection component calculates three thresholds for identifying code smells based on the source code from 50 open source projects. Code Graph Generator generates graphs that represent relationships among classes and methods together with highlighted code smells. The generated graphs are visualized through a graph visualization tool Cytoscape.

![](bbox=[0.1, 0.42, 0.88, 0.7])

# 3.1 Detection and Visualization of Long Method

Long method means that it will make a method difficult to understand if lines of code of a method are too many. As methods are difficult to understand, it will be difficult to maintain the software and increase the cost of maintenance. However, there is no explicit threshold of LOC to indicate what a long method is. In this work, statistics-based thresholds are determined based on the mean value and standard deviation of