# Predicting Severity of Bug Reports using Implicit Tags

Wei-Chen Kao, Chao-Yuan Lee, Chih-Chuan Yang, and Cheng-Zen Yang

Department of Computer Science and Engineering Yuan Ze University, Taiwan, R.O.C.

{wckao, cylee13, tom, czyang}@syslab.cse.yzu.edu.tw

Abstract. For large-scale software projects, bug reports play an important role in software development and maintenance. While many bug reports may be received daily, the severity of the bug reports influences the fixing priority. In this research, we consider the abundant information embedded in tags, and propose a tagging mechanism to assign implicit tags to bug reports by calculating the report similarity. The experimental results show that the proposed tagging mechanism can improve the prediction performance in the most cases.

Keywords: Bug Reports, Severity Prediction, Tagging Mechanism, Similarity Computation

# 1 Introduction

In large-scale software projects, it is very common to receive many bug reports daily. For example, the Eclipse project has received 333,371 bug reports from October 2001 to December 2010 as indicated in [1]. That means the developers have received about 100 bug reports daily. The efficiency of processing such a large number of bug reports becomes an important issue in software maintenance.

To improve the processing efficiency, proper assessment of the severity on bug reports is a major task for planning the following fixation activities. Therefore, many bug tracking systems have a field for reporters to feed back the severity level of a bug report. However, Lamkanfi et al. suggest that a prediction tool should be provided to facilitate the bug triaging process by automatically verifying these reported severity data [2]. The main reason is that reporters may assign incorrect severity levels to bug reports.

For the severity prediction problem, Menzies and Marcus have proposed an automatic approach using text mining and machine learning techniques on a NASA dataset [3]. They developed a SEVERIS tool in the original report processing flow. Therefore, the prediction results can be verified with the review of human analysts. Their study shows that SEVERIS is efficient in the most cases. In 2010, Lamkanfi et al. studied four interesting research questions for severity prediction [2]. In 2011, Lamkanfi et al. compared several well-known classification schemes [4]. In 2012, Yang et al. further discussed the enhancements using feature selection schemes [5]. Xuan et al. proposed a developer prioritization scheme to improve the 2010 work of Lamkanfi et al. [1]. Tian, Lo, and Sun proposed a nearest neighbor approach to improve the 2008 work of Menzies and Marcus [6]. However, these previous studies have not discussed a research