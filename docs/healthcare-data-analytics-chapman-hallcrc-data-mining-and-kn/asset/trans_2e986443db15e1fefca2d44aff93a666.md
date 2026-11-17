

通过FluView在线收集和汇总。¹ ILINet是最有效的疾病监测系统之一，它监测2,700名哨兵门诊卫生保健提供者，并发布每周报告，报告所有前往这些提供者就诊中与流感样疾病（ILI）症状（体温100华氏度或以上、咳嗽和/或喉咙痛且无明显原因）相关的就诊比例。虽然基于调查的监测系统是发现疾病爆发的有效工具，但它们通常会产生高昂的运营成本，并在报告爆发时出现时间滞后，因为传染病病例只有在患者就诊于医生办公室并将相关信息发送给相应公共卫生机构后才会被记录。就CDC而言，流感报告的典型滞后时间为一到两周，较少见疾病的滞后时间甚至更长[29]。在致命传染病爆发（如霍乱）期间，这种延迟可能阻碍早期流行病学评估并导致更多死亡。流行病学的先前工作[34]还表明，在城市地区抗击流行病最有效的方法是迅速将感染者限制在家中。由于该策略只有在早期应用时才有效，因此尽快检测城市地区传染病爆发变得至关重要。一般来说，更早的爆发检测方法可以留出更多时间来部署干预措施，从而降低爆发导致的发病率和死亡率。除了报告时间滞后更长之外，基于哨兵的监测系统还存在人口偏差，因为那些不主动寻求治疗或不回应调查的人对它们来说几乎是不可见的，并且倾向于过度报告更易患病的人群。相比之下，社交媒体数据可近乎实时获得，因此可以提供对流行病规模和动态的更早估计。Twitter等社交媒体平台提供了几乎无限量的公开可用数据，其人口样本量超过纸质调查几个数量级。利用在线社交网络数据，还可以更有效、更及时地找到关键有症状个体以及可能已经感染疾病的其他人。此外，某些社交媒体帖子关联的坐标形式的地理元数据在监测流行病的影响和地理传播方面可以发挥重要作用。在本节中，我们对仅基于社交媒体信号分析的传染病爆发检测和跟踪的最近拟议方法进行了广泛概述。

## 9.2.1 疫情检测

Experiments with unconventional methods using preclinical “health information seeking” for syndromic surveillance have been conducted before the advent of Web 2.0 and social media. 在Web 2.0和社交媒体出现之前，就已使用非传统方法利用临床前“健康信息搜寻”进行综合征监测的实验。

For example, several surveillance systems have been introduced in the past to monitor indirect signals of influenza activity, such as the volume of calls to telephone health advisory lines [23] [33], over-the-counter drug sales [57] and school absenteeism rates [55]. 例如，过去曾引入多种监测系统来监测流感活动的间接信号，例如电话健康咨询热线的呼叫量[23][33]、非处方药销售量[57]和学校缺勤率[55]。

The emergence and rapid widespread adoption of online services, such as search engines and social media platforms like Twitter and Facebook, presented an opportunity for nearly real-time Internet-based surveillance for disease outbreaks based only on the analysis of the data from these services. 在线服务（如搜索引擎以及Twitter和Facebook等社交媒体平台）的出现和快速普及，为仅基于对这些服务数据的分析而进行的近乎实时的基于互联网的疫情监测提供了机会。

This led to the emergence of a new area of research at the intersection of computer science and public health known as “infodemiology” or “information epidemiology” [35]. 这促成了计算机科学与公共卫生交叉领域的一个新研究方向的出现，称为“信息流行病学”或“信息流行病学”[35]。

Infodemiology is an umbrella term for methods that study the determinants and distribution of health information for public health purposes and are aiming at: 信息流行病学是一个总称，指为公共卫生目的研究健康信息的决定因素和分布的方法，旨在：

- developing methodologies and measures to understand patterns and trends for health research;  
- 为健康研究开发理解模式和趋势的方法论和度量；  
- identifying disease outbreaks based on the analysis of these trends;  
- 基于对这些趋势的分析来识别疫情爆发；  
- studying and quantifying knowledge translation gaps;  
- 研究和量化知识转化差距；  
- understanding the predictive value of search and content generation behavior for syndromic surveillance and early detection of emerging diseases.  
- 理解搜索和内容生成行为对综合征监测和新兴疾病早期检测的预测价值。

As a result, several lines of recent work have focused on developing new methods to detect outbreaks of infectious diseases using the data from different types of online services, such as query logs, microblogs and blogs. 因此，最近的几项工作专注于开发新方法，利用不同类型在线服务（如查询日志、微博和博客）的数据来检测传染病爆发。

### 9.2.1.1 使用搜索查询和网站访问日志

An increasing number of people around the world are using the Internet to seek and disseminate health-related information. 世界各地越来越多的人使用互联网来查找和传播健康相关信息。

People search for health information for a variety of reasons: concerns about themselves, their family or friends. 人们出于各种原因搜索健康信息：担心自己、家人或朋友。

According to the National Library of Medicine, an estimated 113 million people in the United States use the Internet to find health-related information with up to 8 million people searching for health-related information on a typical day [60]. 根据美国国家医学图书馆的数据，估计美国有1.13亿人使用互联网查找健康相关信息，在典型的一天中多达800万人搜索健康相关信息[60]。

About 90 million American adults are believed to search for online information about specific diseases or medical problems each year, making the Web search a unique source of information about health trends and major events, such as epidemics. 据信，每年约有9000万美国成年人搜索特定疾病或医疗问题的在线信息，使得网络搜索成为关于健康趋势和重大事件（如流行病）的独特信息来源。

Therefore, an interesting research question from both computer science and public health perspective is whether tracking health information-seeking behavior of people over time can be used to monitor public health in general and for syndromic surveillance, in particular. 因此，从计算机科学和公共卫生角度来看，一个有趣的研究问题是：是否可以通过随时间跟踪人们的健康信息搜寻行为来监测公共卫生，特别是用于综合征监测。

The general idea behind the proposed methods for monitoring public health based on the analysis of query logs of search engines is that the interest of a general public in a certain public health topic can be approximated by the search query activity related to this topic. 基于搜索引擎查询日志分析来监测公共卫生的拟议方法的一般思路是：公众对某个公共卫生话题的兴趣可以通过与该话题相关的搜索查询活动来近似。

Therefore, health information-seeking behavior can be captured and transformed into indicators of disease activity. 因此，健康信息搜寻行为可以被捕获并转化为疾病活动的指标。

Since some search query data can also contain geographical information (generally based on the IP address of the computer, from which a particular query was issued), it may also be possible to detect simple geo-spatial patterns. 由于某些搜索查询数据还可能包含地理信息（通常基于发出特定查询的计算机的IP地址），因此也可能检测到简单的地理空间模式。

Eysenbach [36] explored whether an automated analysis of trends in Internet searches could be useful for predicting the outbreaks of infectious diseases, such as influenza. Eysenbach [36] 探讨了对互联网搜索趋势进行自动分析是否有助于预测流感等传染病的爆发。

He created a Google advertisement campaign, in which the advertisements were triggered by the influenza-related search terms and experimented with different multivariate models to predict the number of ILI cases based on the advertisement campaign statistics. 他创建了一个Google广告活动，其中广告由与流感相关的搜索词触发，并尝试了不同的多元模型，根据广告活动统计数据预测ILI病例数。

He found out that the number of clicks on online advertisements has the highest correlation with traditional surveillance measures. 他发现，在线广告点击次数与传统监测措施的相关性最高。

He also observed that the weekly number of flu-related advertisement clicks has even higher correlation with ILI reports from sentinel physicians for the following week, suggesting systematic mining of search engine logs could be a valuable addition to traditional surveillance methods for those conditions, when the patients consult the Internet before visiting a physician. 他还观察到，每周与流感相关的广告点击次数与下周哨兵医师报告的ILI病例的相关性甚至更高，这表明，当患者在就医前咨询互联网时，系统性地挖掘搜索引擎日志可能成为传统监测方法的宝贵补充。

A joint study by CDC and Yahoo! suggested that Internet searches for specific cancers correlate with their estimated incidence, mortality and the volume of related news coverage [22]. CDC与Yahoo!的一项联合研究表明，特定癌症的互联网搜索与其估计发病率、死亡率和相关新闻报道量存在相关性[22]。

They concluded that media coverage appears to play a powerful role in prompting online searches for cancer information. 他们得出结论，媒体报道似乎在促使人们在线搜索癌症信息方面发挥着强大作用。

Ginsberg et al. [45] processed search logs containing hundreds of billions of search queries submitted to the Google search engine between 2003 and 2008 and estimated a simple linear regression model to predict the log-odds of the percentage of ILI-related physician visits in a geographical region based only on the log-odds of ILI-related queries for the same geographical region. Ginsberg等人[45]处理了2003年至2008年间提交给Google搜索引擎的包含数千亿条搜索查询的搜索日志，并估计了一个简单的线性回归模型，仅根据同一地理区域ILI相关查询的log-odds来预测地理区域ILI相关医师就诊百分比的log-odds。

Estimates produced by this model resulted in the Pearson correlation coefficient of 0.97 with the CDC-reported ILI statistics. 该模型产生的估计值与CDC报告的ILI统计数据的皮尔逊相关系数为0.97。

This work resulted in creation of the Google Flu Trends service,2 which estimates the current flu activity around the world based on the volume of search queries to the Google search engine. 这项工作促成了Google流感趋势服务的创建，²该服务根据Google搜索引擎的搜索查询量来估计全球当前的流感活动。

Google Flu Trends is used to successfully track influenza rates on a daily basis, up to 7 to 10 days faster than CDC’s FluView [13]. Google流感趋势被用于成功地每日跟踪流感率，比CDC的FluView快7至10天[13]。

Nevertheless, similar to sentinel surveillance, systems based on the analysis of search engine query logs also suffer from population 尽管如此，类似于哨兵监测，基于搜索引擎查询日志分析的系统也存在人口

1 http://www.cdc.gov/flu/weekly/
2 http://www.google.org/flutrends

