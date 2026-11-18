# A Cross Language Plagiarism Detection Based on Cloud Computing

Chih-Tien Fan, Nguyen Dang Minh, and Husaini Muhammad
National Chiao Tung University
1001 University Road, Hsinchu, Taiwan 300, ROC
admin@ctfan.idv.tw, nguyendangminh@gmail.com,
bravopalra@gmail.com

Abstract. Nowadays, language barrier is getting lower, especially for the students. Most of them know at least one foreign language. Even that, translation through the cloud is getting popular. There are many machine translation services can be access easily via Internet. These services work accurately and support many languages. They are even embedded by default in web browser of users and in mobile devices. This is easiest way for a student to translate a sentence from any language, and of course easy for cross-language plagiarism too. It makes plagiarism is getting difficult to detect. In this paper, we exploited cloud services and cloud computing model for detecting cross-language plagiarism. We downloaded a translation of the article from a website of Vietnam and Vietnamese local news provider then used as a test dataset. These articles were first translated into the English using translation services on the Web. Again, each translated sentences were sent to the web search engine to find related articles. Then, we compared this sentence with each sentence in the related articles to find out its score of plagiarism. Finally, we computed the score of plagiarism of this article. Experiment results show that the accuracy of detection is slightly higher than 0.5.

Keywords: Plagiarism detection, Cross-language plagiarism detection, Cloud computing, MapReduce.

# 1 Introduction

Nowadays, language barrier is getting lower, especially to student. Most of students know at least one foreign language. Even that, translation through the cloud is getting popular. There are many machine translation services can be access easily via Internet. These services are accurate, fast and reliable. Especially, they support many languages. For example, most popular translation service is Google Translate [17]; it is now in 80 languages. And Bing Translator of Microsoft [18] is in 49 languages.

These services even be embedded by default in web browser of users, in mobile devices such as smart phone, tablet. This is easiest way for a student to translate a sentence from any language, and of course easy for cross-language plagiarism, too. It makes plagiarism is getting difficult to detect [21]. Students use Internet to search the