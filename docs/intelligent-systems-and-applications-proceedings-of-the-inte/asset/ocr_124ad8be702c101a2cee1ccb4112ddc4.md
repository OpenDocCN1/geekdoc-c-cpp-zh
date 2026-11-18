important than a queried keyword that was queried once, TF should be incorporated into the design of Vki. Additionally, because one formal concept may contain multiple articles and each queried keyword may have a different TF value, Vki is redefined as follows where n is the number of objects in the formal concept:

\[ V_{k_i} = \begin{cases} \frac{1}{n} \sum TF \text{ of } k_i, & \text{if } k_i \in B, \\ 0, & \text{if } k_i \notin B. \end{cases} \tag{3} \]

The process of HAC is identical to Jain and Dubes[8].

# 3.2 FCA+SVM

Similar to FCA+HAC, the concept vector CV is identical to Equation (2) and (3). For clustering using SVM, Libsvm [2]was used.

# 3.3 SOM clustering

To use SOM, a feature vector (FV) for each article must be generated. The FV for the blog post d_i is defined as follows:

\[ FV_{da} = (V_{k_1}, V_{k_2}, ..., V_{k_m}) \]

wherem is the number of queried keywords, and k_i is the i^th queried keyword and V_{k_i} is redefined as follows:

\[ V_{ki} = \begin{cases} (TF \text{ of } k_i, & \text{if } k_i \in d_a \\ 0 & , \text{if } k_i \notin d_a \end{cases}, i = 1 \text{ to } m \tag{4} \]

In this paper, a 1×5 SOM neural network [12]is used.

# 4 Experiments and Analysis

The BC database collected 921 articles from October 7, 2009, through April 1, 2013. According to Yahoo! Directory, the articles were classified into five categories after removing invalid articlesand excluding the categories that had fewer than 10 posts. The five categories had a total of 681 posts. Among them, 105 posts were in news and media, 195 posts in entertainment, 155 in computer and Internet, 68 posts in education, and 158 posts in recreation.

The set of keywords extracted from FKRP and the set of queried keywords without using TF/TF in the clustering process were labeled as FKRPki and QKki, respectively. Also, the set of keywords extracted from FKRP and the set of queried keywords that utilized TF/TF in the clustering process were labeled FKRPki+tf and QKki+tf, respectively. To show that it is better to use queried keywords than keywords extracted from