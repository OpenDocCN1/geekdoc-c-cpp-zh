ism function. However, our system has all three characteristics: detecting cross language plagiarism, paralleling by MapReduce model, and exploiting Cloud technology.

# ## 3 System Design

In this system, the process is divided into phases connected together by Hadoop pipeline. Output of one phase will be input of the follow phase. All that phases are implemented using Hadoop MapReduce [11], each one is one Map – Reduce circle.

In Translation phase, suspicious documents are translated into English by Google Translate API. The next step is Candidate retrieval step divided into 3 phases:

![](bbox=[0.3, 0.31, 0.7, 0.65])

+   1. Splitting phase: Each translated suspicious document is split into chunks of one sentence.
+   2. Searching phase: Each chunk will be sent to Google Web Search as search query to get list of web pages that are most related to that chunk.
+   3. Crawling phase: All web pages are downloaded. Then the system extracts their text contents using Boilerpipe library.

The next step is Detail comparison has only one phase – Comparison. In this phase, extracted text contents are compared with translated suspicious document. The output will be input of Summarization phase which decides whether the suspicious document is plagiarized or not.