
"#" 是注释，我们使用该部分来记录页面的 URL，供 ScoreProcessor 使用。

SVM 类调用 SVMrank 来学习训练集或进行排名。
ScoreProcessor 类将 SVMrank 在每个方面为每个页面生成的分数整合为页面的最终分数。

## 2) 支持向量机工具

本文选择了 SVMrank[7] 作为支持向量机工具。SVMrank 是 SVMLight[8] 针对排序 SVM 的扩展。SVMlight 是一种使用 C 编程语言实现的支持向量机工具。它能够解决模式识别、分类、回归和排序问题。它能够处理成千上万个支持向量。SVMrank 在解决排序问题方面效率高得多。

## 5 实验系统

### 5.1 系统设计

### 1) 网络爬虫

我们选择 Apache Nutch 作为系统中的网络爬虫模块。Nutch 是一个用 Java 编写的开源网络爬虫。它致力于让每个人都能以低成本使用高性能 Web 搜索引擎。在早期版本中，Nutch 包含一个基于 Lucene[9] 的索引器和一个完整的搜索器界面。升级到 1.3 版本后，Nutch 不再包含索引器，而是使用一个名为 Solr 的独立企业全文搜索平台，该平台也基于 Lucene，这使其更加灵活。并且使用 Hadoop[10] 使其能够处理数以亿计的网页。

### 2) 全文搜索平台

本文将 Nutch 与 Solr 集成。Solr 是 Apache Lucene 项目的一个开源企业搜索平台。其主要功能包括强大的全文搜索、命中高亮显示、分面搜索、近实时索引、动态聚类等。与 Nutch 一样，Solr 也用 Java 编写，并在 Tomcat 等 Servlet 容器中运行。Solr 其核心使用 Lucene Java 搜索库进行全文索引和搜索，并提供类 REST 的 HTTP/XML 和 JSON API，使其几乎可以从任何编程语言中轻松使用。Solr 强大的外部配置使其无需 Java 编码即可针对几乎任何类型的应用进行定制，并且在需要更高级定制时，它拥有广泛的插件架构。Solr 自带一个简单的单词分词器，在索引时无法满足中文分词的需求。因此，我们需要一个高效的中文分词器。本文选择了 IK 分析器[11] 2012，它是一个独立的 Java 分析器组件，并且易于与 Solr 集成。

### 5.2 实验数据收集

本文使用 Ubuntu Server 12.04 LTS 操作系统、JDK 1.7 和 Eclipse Juno 作为开发环境。使用了 Nutch 1.6 和 Solr 3.6，Solr 使用 Tomcat 6。SVMrank 需要一个训练集来学习并获取支持向量作为基准，以便进行进一步排名。因此，第一步是获取训练集。我们手动选择了一些与航运行业相关的网站和一些不相关的网站作为初始 URL 种子，列表的一部分如下：

- http://www.portofhamburg.com/en
- http://www.portofmelbourne.com/
- http://www.portofantwerp.com/en
- http://www.portofamsterdam.com/
- http://www.portofelixstowe.co.uk
- http://www.seattle.gov/Pages/default.aspx
- http://www.portofhouston.com/
- http://www.portofoakland.com
- http://www.portoflosangeles.org/
- http://www.portoftacoma.com
- http://www.portofrotterdam.com/en/Pages/default.aspx
- http://www.portofhelsinki.fi/frontpage
- http://www.portofsandiego.org/
- http://www.portofhalifax.ca/
- http://www.portofcork.com/
- http://www.portofvirginia.com/

### 图 3. URL 种子列表示例

分别使用 Nutch 抓取两个列表中的 URL，为两个集合各抓取约 7000 个网页。然后使用 bin/nutch readseg -dump 命令将页面文本转储到文件中，结果如下：

```
Recno: 664
URL: http://portofmontana.org/
ParseText::
Home Page || The Port of Montana 1-866-561-5065 Home Distribution Foreign Trade Zone Warehousing &amp; Storage Solutions Who We Are Location Contact Economic Development/FTID The Port of Montana , located in the heart of Southwestern Montana, is a strategic gateway to rail and highway distribution. These transportation networks offer the most reliable and efficient access to markets across the United States and around the world. By leveraging our location, railroad and interstate connections in combination with our transportation expertise, we provide our customers with a specialized business solution at the lowest cost. Learn more » Economic Development The Port of Montana was created to increase economic development and job opportunities through transportation, warehousing and distribution services. The Port of Montana has been very diligent, aggressive and creative in securing new business and economic development opportunities that directly benefit Montana. Learn more » © 2010-2013 The Port of Montana | Home | Contact
```

### 图 4. 抓取数据转储示例

转储的文本文件中包含每个页面的 URL 和文本。可以调用 MFS 来处理这些文件，以获取 SVMrank 学习和进行进一步排名所需的支持向量。

获取基准后，使用同样的方式获取待排名页面的文本，调用 MFS 处理文本并获取向量，供 SVMrank 进行排名。

### 5.3 结果与分析

使用 MFS 算法对 3297 个页面进行排名后，它们的分数发生了显著变化。3088 个页面的分数有所提高，196 个页面的分数降至 0，这意味着它们不包含任何方面词典中的任何单词，因此与航运主题完全无关，例如 MSN 娱乐频道。一些与航运主题相关的页面分数大幅提高，例如弗吉尼亚港、安特卫普港、克利夫兰港等门户网站。而对于大多数与航运主题关系不大的页面，其分数提升幅度不如与该主题相关的页面，例如来自 MIT 和微软的页面。

Nutch 使用的默认网页排名算法是 OPIC(Online Page Importance Computation)，它是为静态图设计的。我们将其与 MFS 进行了比较，如下所示：

### 表 2. OPIC 和 MFS 的比较（相关页面）

| 页面来源 | OPIC 的分数 | MFS 的分数 |
| :--- | :--- | :--- |
| 费利克斯托港 | 8.989×10⁻⁴ | 1.565 |
| 弗吉尼亚港 | 8.756×10⁻⁴ | 5.587 |
| 蒙特利尔港 | 5.183×10⁻⁴ | 2.257 |
| 安特卫普港 | 0.030 | 6.008 |
| 克利夫兰港 | 3.390×10⁻⁴ | 2.136 |
| 汉堡港 | 5.160×10⁻⁴ | 1.721 |
| 哈利法克斯港 | 6.536×10⁻⁴ | 1.778 |
| 埃弗雷特港 | 6.33×10⁻⁴ | 1.718 |
| 科克港 | 5.999×10⁻⁴ | 1.245 |
| 阿拉斯加港 | 0.019 | 1.309 |
| MSN 娱乐 | 0.019 | 0.0 |
| 麻省理工学院 | 0.163 | 0.263 |
| 微软 | 0.012 | 0.262 |
| AOL.com | 0.016 | 0.0 |
| china.coach.com | 5.188×10⁻⁴ | 0.0 |
| 福特 | 0.017 | 0.332 |
| 探索频道 | 0.022 | 0.497 |
| 福克斯体育 | 0.019 | 0.375 |
| 国家美术馆 | 0.019 | 0.26 |
| 惠普 | 0.015 | 0.223 |

从上述结果可以清楚地看出，MFS 为与航运主题相关的页面提供了更合理的分数。因此，我们可以得出结论：MFS 算法是可行的，它能够有效确定网页是否与给定主题相关以及相关程度如何，并且具有高度的区分度。

## 致谢

该工作得到上海海事大学研究基金项目（编号 201304069）、上海张江高科技园开发特别基金（ZJ2012-ZD-008）、国家海洋局中国研究基金项目（201305026）和上海市教育委员会创新项目（编号 12ZZ157）的支持。

## 参考文献

- 1. Nutch。http://nutch.apache.org/
- 2. Solr。http://lucene.apache.org/solr/
- 3. 维基百科。http://en.wikipedia.org/wiki/Support_vector_machine
- 4. S. Brin 和 L. Page。大规模超文本 Web 搜索引擎的解剖。计算机网络与 ISDN 系统，第 107–117 页。（1998）
- 5. T. Havaliwala。主题敏感 PageRank[A]。在第 11 届国际万维网会议论文集[C]中，2002。
- 6. P.M.E. De Bra 博士，R.D.J. Post 博士。在 WWW 中搜索任意信息：面向 Mosaic 的 Fish-Search。http://www.win.tue.nl/~debra/wwwr94/article.html (1994)
- 7. SVMrank。http://www.cs.cornell.edu/people/tf/svm_light/svm_rank.html
- 8. SVMlight。http://svmlight.joachims.org/
- 9. Lucene。http://lucene.apache.org/
- 10. Hadoop。http://hadoop.apache.org/
- 11. IK 分析器。https://code.google.com/p/ik-analyzer/
