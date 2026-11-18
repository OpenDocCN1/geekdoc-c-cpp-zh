+   2) Choose n pages from web page repository that pages related and unrelated to the topic have about the amount n t/2.
+   3) Extract text from web pages.
+   4) Count up each word's frequency in dict_t-dict_i for each page.
+   5) Take each word as a feature, its frequency as value, and generate n m-dimensional vectors.
+   6) For i facets, take the n m-dimensional vectors achieved from last step as the training set for the support vector machine. Then call the SVM to learn the training set to get i support vectors.
+   7) For x web pages to be ranked, extract text from them.
+   8) Count up each word's frequency in dict_t-dict_i for each page.
+   9) Take each word as a feature, its frequency as value, and generate n m-dimensional vectors.
+   10) Call the SVM to rank these x pages using learned support vectors.

# 4.3 Algorithm Implementation

# 1) Program Development

We used Java programming language to realize the MFS algorithm, it consists of four main classes:Rank.java, TextProcessor.java, SVM.java and ScoreProcessor.java.

The Rank class is the main entry of the whole program, it uses some methods of TextProcessor, SVM and ScoreProcessor.

The TextProcessor is used for reading the initial dictionary and the web page repository and producing vectors for SVMrank.

```
<line> = . <target> qid:<qid> <feature>:<value> <feature>:<value> ...
<feature>:<value> # <info>
<target> = . <float>
<qid> = . <positive integer>
<feature> = . <positive integer>
<feature> = . <positive integer>
<value> = . <float>
<info> = . <string>
```

Fig. 1. Vector format for SVMrank

So every line should be like this:

```
103 qid:1 1:65 2:0 3:0 4:0 5:0 6:0 7:0 8:0 9:0 10:2 11:6 12:2 13:5 14:6 15:10 16:0
17:0 18:0 19:0 20:0 21:9 22:0 23:24 24:25 25:0 26:0 27:3 28:3 29:0 30:0 31:0 32:0 33:0
# http://blog.portovisinia.com/my-blog/environmental/
```

Fig. 2. Sample vector

Take the above line for example, 103 is the target value equals to the sum of all the words' frequency. Set qid=1 for all vectors because only one ranking is needed. The features in feature:value pairs like 1:65, 2:0 represents one word in the facet dictionary, the number following it is the word's frequency in this page. Text after