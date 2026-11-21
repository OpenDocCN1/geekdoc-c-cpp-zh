# 缺失数据多重插补 SAS 使用指南









## 关于本书

## 目的

Multiple Imputation of Missing Data Using SAS provides both theoretical background and constructive solutions for those working with incomplete data sets in an engaging example-driven format. It offers practical instruction on the use of SAS for multiple imputation and provides numerous examples using a variety of public release data sets.

## Is This Book for You?

Written for users with an intermediate background in SAS programming and statistics, this book is an excellent resource for anyone seeking guidance on multiple imputation. The authors cover PROC MI and PROC MIANALYZE in detail along with other procedures used for analysis of complete data sets. They guide analysts through the multiple imputation process, including evaluation of missing data patterns, choice of an imputation method, execution of the process, and interpretation of results.

## Prerequisites

An intermediate level of SAS programming and statistics is recommended.

## Scope of This Book

The authors cover PROC MI and PROC MIANALYZE in detail along with other procedures used for analysis of complete data sets. They guide analysts through the multiple imputation process, including evaluation of missing data patterns, choice of an imputation method, execution of the process, and interpretation of results. Many applications using real-world data sets are presented.

## About the Examples

## Software Used to Develop the Book's Content

SAS v9.4 is used throughout the book. PROC MI and PROC MIANALYZE are highlighted along with use of a variety of standard and SAS SURVEY procedures.

## Example Code and Data

Example code and data are available from the book website. You can access the example code and data for this book by linking to the Berglund author page at http://support.sas.com/publishing/authors.

Select the name of the author. Then, look for the cover thumbnail of this book, and select Example Code and Data to display the SAS programs that are included in this book.

For an alphabetical listing of all books for which example code and data is available, see http://support.sas.com/bookcode. Select a title to display the book's example code.

If you are unable to access the code through the website, e-mail saspress@sas.com.

## Output and Graphics Used in This Book

All output and graphics were created using SAS v9.4.

## Additional Resources

Applied Survey Data Analysis and website: http://www.isr.umich.edu/src/smp/asda/.

IVEware software download and documentation is available at: iveware.org.

## Keep in Touch

We look forward to hearing from you. We invite questions, comments, and concerns. If you want to contact us about a specific book, please include the book title in your correspondence to saspress@sas.com.

## To Contact the Author through SAS Press

By e-mail: saspress@sas.com
Via the Web: http://support.sas.com/author_feedback

## SAS Books

For a complete list of books available through SAS, visit http://support.sas.com/bookstore.
Phone: 1-800-727-3228
Fax: 1-919-677-8166
E-mail: sasbook@sas.com

## SAS Book Report

Receive up-to-date information about all new SAS publications via e-mail by subscribing to the SAS Book Report monthly eNewsletter. Visit http://support.sas.com/sbr.

## Publish with SAS

SAS is recruiting authors! Are you interested in writing a book? Visit http://support.sas.com/saspress for more information.

## About The Authors

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_13_0.png)

Patricia Berglund is a Senior Research Associate in the Survey Methodology Program at the University of Michigan Institute for Social Research (ISR). She has extensive experience in the use of SAS for data management and analysis. She is a faculty member in the ISR's Summer Institute in Survey Research Techniques and also directs the ISR's SAS training programs. Berglund also teaches a SAS Business Knowledge Series class titled "Imputation Techniques in SAS." Her primary research interests are mental health, youth substance issues, and survey methodology.

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_13_1.png)

Steven Heeringa is a Senior Research Scientist at the University of Michigan Institute for Social Research (ISR) where he is Director of the Statistical Design Group. He is a member of the Faculty of the University of Michigan Program in Survey Methods and the Joint Program in Survey Methodology at the University of Maryland. Heeringa is a Fellow of the American Statistical Association and elected member of the International Statistical Institute. He is the author of many publications on statistical design and sampling methods for research in the fields of public health and the social sciences. Heeringa has over 35 years of statistical sampling experience in the development of the ISR's National Sample design, as well as research designs for the ISR's major longitudinal and cross-sectional survey programs.

Learn more about these authors by visiting their author pages, where you can download free book excerpts, access example code and data, read the latest reviews, get updates, and more: http://support.sas.com/berglund http://support.sas.com/heeringa

## Acknowledgements

We gratefully acknowledge the anonymous technical reviewers along with editors and production staff at SAS Institute who made many excellent suggestions. Their help made this a much better book overall.

Special thanks go to our colleagues Dr. Trivellore Raghunathan and Dr. Brady West for their work and leadership in the area of multiple imputation.

Additional thanks to SAS employees Stacey Hamilton, Patsy Poole, Katie Whitley, Rob Agnelli, and Dr. Catherine Truxillo who each supported and encouraged our work on this book.

# Chapter 1: Introduction to Missing Data and Methods for Analyzing Data with Missing Values

- 1.1 Introduction
- 1.2 Sources and Patterns of Item Missing Data
- 1.3 Item Missing Data Mechanisms
- 1.4 Review of Strategies to Address Item Missing Data
- 1.4.1 Complete Case Analysis
- 1.4.2 Complete Case Analysis with Weighting Adjustments
- 1.4.3 Full Information Maximum Likelihood
- 1.4.4 Expectation-Maximization Algorithm
- 1.4.5 Single Imputation of Missing Values
- 1.4.6 Multiple Imputation
- 1.5 Outline of Book Chapters
- 1.6 Overview of Analysis Examples

## 1.1 Introduction

Over the past half-century, statistical analysts have employed a wide range of techniques to address the theoretical and practical question of “what do I do about missing values?” These techniques have ranged from a simple default of dropping observations with missing data values from analysis (the list-wise deletion default in SAS and most other major software systems) to highly sophisticated methods for modeling the missing data mechanism in order to derive imputed values or to conduct a complex maximum likelihood analysis. There is no single approach that is optimal for all missing data problems—either in theory or in practice. Fortunately for the data analyst, SAS and other major statistical analysis software packages now provide their users with robust procedures tailored to address differing problems of missing data. *Multiple Imputation of Missing Data Using SAS* is written to serve as a practical guide for those dealing with general missing data problems in fields such as the social, biological, and physical sciences; medical and public health research; education; business; and many other scientific and professional disciplines. Central to this book is the method of multiple imputation (MI) for item missing data. Supported by the SAS PROC MI and PROC MIANALYZE procedures, MI is based on a powerful set of methods for both filling in the missing values in the user data set and for performing robust statistical estimation and inference using the completed data sets.

The combination of basic theoretical background and extensive practical applications using SAS (v9.4) presented in this volume provides a solid foundation for understanding and resolving missing data problems using the multiple imputation method. The applications presented in Chapters 4 through 8 address a number of common missing data problems and imputation approaches using PROC MI and PROC MIANALYZE along with various descriptive and inferential tools for analysis of complete data sets. All examples stress the three-step process of multiple imputation: 1) selection of an appropriate data model for the imputation and application of an appropriate imputation method using PROC MI; 2) analysis of complete data sets using standard or SURVEY procedures; and 3) synthesis of analytic results for statistical inference using PROC MIANALYZE.

## 1.2 Sources and Patterns of Item Missing Data

Missing data takes many forms and can be attributed to many causes. For example, in data derived from surveys, item missing data occurs when a respondent elects not to answer certain questions, resulting in only a “don’t



“know”或“refused”响应。未能响应可能源于希望回避回答性质敏感或被认为具有侵入性的问题（例如，非法行为、与收入相关或病史问题），或仅仅是缺乏回答问题所需的知识（例如，过去30天内耐用品支出）。更广泛地说，在观察性和实验性研究中，缺失观测可能由于错过临床预约、设备故障或其他干扰预定测量的情况而产生。例如，停电导致环境数据采集仪器在一段时间内停用，会导致缺失数据问题。在流行病学（Schenker et al. 2010）和遗传学（Bob et al. 2011）等某些研究环境中，“缺失数据”实际上更好地标记为“未观测数据”，并使用包括MI在内的强大新统计工具，根据与同一项或不同研究中观察到的变量的强关联来插补未观测数据。

缺失数据问题可以基于Little和Rubin（2002）采用的符号和分类法进行分类。就符号而言，分析感兴趣的数据是n×p矩阵Y的真实底层值，该矩阵由i=1,...,n行（样本病例）和j=1,...,p个变量组成，每个病例的Yi = {Yi1 ...,Yip}。然后将感兴趣变量的这组真实底层值分解为两个变量子向量，Y = {Yobs, Ymis}，其中Yobs是观察到的变量值集合，Ymis是缺失且必须插补的变量值（Heeringa, West, and Berglund 2010）。底层数据中单个变量及其关系的统计特性由分布模型f(y|θ)控制。我们的分析兴趣在于对参数θ或这些参数的函数进行推断。最大似然（ML）方法常用于分析，尽管也可以采用相应的贝叶斯分析和推断方法。除了底层数据的分布模型外，缺失数据问题还包括第二个统计模型g(m|ψ)，它控制决定Yij的真实值是缺失（Mij=1）还是观察到（Mij=0）的随机过程。与真实数据值的Y矩阵对应的是一个相同维度的第二个数组M，由指示值组成，用于标记Y的相应元素是缺失还是观察到。

为了帮助我们更好地了解缺失数据问题并选择合适的插补策略，统计学家为最常见的缺失数据问题创建了一个两部分的分类法。第一个维度称为缺失数据模式，顾名思义，它定义了构成我们分析数据集的数据病例（i=1,...,n）和变量（j=1,...,p）之间缺失观测（由M矩阵表示）的特定分布。

最常见的缺失数据模式称为泛化或任意模式——即缺失数据结构中没有特定模式。如图1.1示意图中带有“？”的单元格所示，缺失观测以非系统的方式分布在病例和变量中。图1.1所示的任意缺失数据模式可以使用马尔可夫链蒙特卡罗（MCMC）或完全条件规范（FCS）方法进行插补处理，这两种方法均可在PROC MI中使用。

### 图1.1：缺失数据的泛化模式

| | 变量 |
|---|---|
| Obs | V1 | V2 | V3 |
| 1 | | | ? |
| 2 | ? | ? | |
| 3 | ? | | ? |
| 4 | | ? | |
| 5 | ? | | |

某些数据采集过程会在数据中产生更具结构性或系统性的缺失模式。例如，在多阶段医学研究中，当整个数据采集阶段（如抽血或获取随访所需的病历）需要受试者特别同意时，可能会出现缺失数据。如果没有研究受试者对此类数据采集的同意，则研究整个阶段的所有变量都会出现缺失数据。其结果是类似于图1.2所示的单调缺失数据模式。纵向调查中对后续波次的无响应也可能产生单调的项目缺失数据模式。单调缺失数据模式适用于比一般缺失数据模式所需方法更简单的假设的插补方法，并且在PROC MI中得到高效处理。事实上，在第6章中，我们将考虑一个两步程序，该程序在选定变量中插补少量缺失数据，以将具有泛化缺失数据模式的问题转换为对于缺失率最高的关键变量具有单调模式的问题。我们在此指出，分析人员始终可以选择使用适用于任意缺失数据模式更一般情况的程序（如FCS方法）来处理单调缺失数据模式。

### 图1.2：单调缺失数据模式

| Obs | V1 | V2 | V3 |
| :--- | :--- | :--- | :--- |
| 1 | | | |
| 2 | | | |
| 3 | | | ? |
| 4 | | ? | ? |
| 5 | ? | ? | ? |

第三种缺失数据模式出现在采用随机化程序的研究中，这些程序允许对研究观测子集的选定变量出现项目缺失数据。该技术称为矩阵抽样或“按设计缺失”抽样（Thomas et al. 2006），通常与模块化数据观测集（例如，体能测试或一组调查问题）一起使用。在采用矩阵抽样的调查数据采集中，指定的核心问题子集会向所有受访者提问，而更深入问题的额外模块则随机分配给参与者的子样本。矩阵抽样设计倾向于产生非单调缺失数据结构，如图1.3所示。

### 图1.3 矩阵抽样（按设计缺失）

| Obs | 变量 | | |
| --- | --- | :--- | :--- |
| | V1 | V2 | V3 |
| 1 | | ? | |
| 2 | | ? | |
| 3 | | | ? |
| 4 | | | ? |
| 5 | | | ? |

对于这种类型的缺失数据模式，多重插补通常是分析这些数据的主要工具（Raghunathan and Grizzle 1995）。可以使用PROC MI配合适用于任意缺失数据模式的插补方法（如FCS）。与任何插补问题一样，推荐的插补方法取决于缺失数据的模式和要插补的变量类型。

## 1.3 项目缺失数据机制

统计学家缺失数据问题两部分分类法的第二个维度称为缺失数据机制。单个变量的缺失数据分为三类之一：完全随机缺失（MCAR）、随机缺失（MAR）和非随机缺失（MNAR）。如果某个项目值缺失的概率完全是随机的，既不取决于病例的缺失值\(Y_{mis}\)，也不取决于病例的任何观察变量\(Y_{obs}\)，则缺失数据为MCAR。本书所涵盖程序的项目缺失数据更现实的假设是数据是随机缺失（MAR）。MAR假设要求，条件于病例的观察数据\(Y_{obs}\)，某个值缺失的概率不取决于缺失项目的真实值\(Y_{mis}\)。例如，用于为\(Y_{mis}\)绘制插补值的预测分布可能是一个回归模型，其中预测变量从\(Y_{obs}\)中选择。在实践中，MAR假设可能并不严格适用于所有缺失项目。如果变量值缺失的概率取决于缺失值，且无法由剩余观察变量\(Y_{obs}\)充分解释，则缺失数据机制被标记为非随机缺失（MNAR）。例如，在考虑户主的观察年龄、性别、教育和婚姻状况后，如果家庭收入测量值的项目缺失数据概率取决于底层美元价值，则该问题是MNAR。

Little和Rubin（2002）将缺失数据机制分类为基于似然推断的“可忽略”机制，前提是满足两个条件：1）缺失数据为MAR（缺失性不依赖于\(Y_{mis}\)）；2）数据分布的参数\(f(y|\theta)\)与缺失数据机制模型\(g(M|\psi)\)的参数不同。（对于贝叶斯推断，第二个条件要求\(\theta\)和\(\psi\)的先验分布是独立的。）从我们作为缺失值数据分析人员的角度来看，这两个条件中第一个更重要。如果数据分布和缺失数据生成模型的参数空间不相异，似然推断仍然有效，尽管在统计上效率较低。

一个常见的问题是，“能否在SAS中检验MAR假设？”当前版本的SAS/STAT软件（SAS/STAT 13.1）通过PROC MI中的新MNAR语句实现了对MAR假设偏离的敏感性分析。有关详细信息，请参阅PROC MI文档。此外，Little（1988）提出了一个似然比检验，用于检验数据为MCAR的原假设与数据为MAR（条件于一组定义的观察协变量）的备择假设。尽管在某些特殊情况下有用，但此检验不足以确定缺失数据机制是可忽略的。关于选择偏差的计量经济学文献（例如，Amemiya, 1985; Heckman, 1976）提出了几种检验数据为MAR与MNAR备择假设的原假设的检验。然而，正如Little（1985）所指出的，这些检验



对正确的模型规范非常敏感。Schafer (1997) 描述了许多数据收集设计，其中缺失数据机制明显可忽略（双重抽样、多重检测的医学筛选、矩阵抽样等），也有其他设计，不清楚缺失数据机制是否可以忽略（人们不在家的样本调查、阻止数据收集的实验中出现的意外问题等）。解决可能偏离 MAR 假设的一种方法是增加插值模型中的变量数量，从而使假设更合理（Schafer 1997）。偏离 MAR 假设的极端情况可能需要特殊方法，这些方法要求明确建模缺失数据机制。MNAR 问题的插值方法超出了本书的范围，因此我们将读者引向关于潜在方法的统计文献。Little and Rubin (2002) 第 15 章是了解 MNAR 缺失数据方法的良好起点。

## 1.4 解决项目缺失数据策略回顾

### 1.4.1 完整案例分析

解决缺失数据问题的第一种也是最简单的方法是完整案例分析。大多数 SAS 分析过程默认采用列表式删除，并会自动将任何带有项目缺失数据的案例从分析中剔除。面对缺失数据问题的许多分析人员会质疑插值（或替代缺失数据程序）是否真正必要，同时还要考虑进行分析所需的额外工作。虽然单个变量 1% 到 5% 的项目缺失数据率不太可能仅基于完整案例产生单变量估计的重大偏差，但对复杂多变量分析中的缺失数据案例进行列表式删除可能导致统计信息的重大损失。项目缺失数据的分析影响既是实际的，也是统计的。列表式删除的一个实际后果是，它允许分析样本的大小和构成取决于分析中包含的变量，这使得在各种分析方法中难以保持一组标准化的输入。由于项目缺失数据而对案例进行列表式删除的其他统计影响包括有效或“工作”样本量减少和精度损失，无论缺失数据机制如何。如果缺失数据是 MAR，对案例进行列表式删除可能导致完整案例的分析出现偏差。当然，如果缺失数据的总体比率或单个关键变量（例如，家庭收入、舒张压）的个体比率较高（例如，5% 到 10%），则不同分析的精度损失和案例计数不稳定性以及 MAR 下的偏差潜力将增加。在这些情况下，最佳做法是采用最大似然估计方法或缺失数据插值，以最大限度地利用完整案例和不完整案例中的观测数据。

### 1.4.2 带权重调整的完整案例分析

处理缺失数据的第二种选择是分析完整案例，但引入额外的权重调整，以补偿关键变量或一组变量上的项目缺失数据。使用权重来补偿缺失数据通常仅限于单调缺失数据模式，即每个案例中大量变量缺失。调查或其他数据收集中的单位无应答、阶段无应答以及小组调查中的纵向流失，都会产生缺失数据模式，在这些模式中，全局权重调整——适用于数据的多种分析形式——是补偿缺失观测的适当且实用的选择。在实践中，对基础权重变量进行调整以解决单个变量上的项目缺失数据，往往会导致困难，因为每个目标变量都需要不同的调整因子。从分析角度看，按变量加权的方法适用于单变量分析，但在多变量分析中应选择哪个变量特定权重呢？另一个问题是，用于构建基础权重的数据访问受到限制，使得后续的权重调整变得不可能。出于这些原因，插值通常被认为是解决广义项目缺失数据模式的更好策略。

### 1.4.3 全信息最大似然

对于某些项目缺失数据问题，首选方法可能是几种最大似然方法之一，这些方法旨在找到感兴趣的参数估计值 \(\hat{\theta}\)，以最大化似然函数 \(L(\theta|Y_{obs})\)。全信息最大似然（FIML）方法（Enders 2001）直接最大化一个似然函数，其中不完整案例仅对参数估计提供支持，这些参数的充分统计量是该案例观测值的函数（例如，观测 \(Y_1\) 的 \(\mu_1, \sigma_1\)；观测 \(\{Y_1, Y_2\}\) 的 \(\sigma_{12}\)）。在统计文献中，FIML 的许多常见应用用于结构方程建模（SEM）或其他潜在变量模型分析，在这些分析中，完整数据 Y 被假设服从参数向量 \(\theta=\{\mu, \Sigma\}\) 的多元正态分布。FIML 方法在 PROC CALIS 中可用——这是一个标准的 SAS 过程，用于进行 SEM 或其他相关形式的潜在变量建模。FIML 方法要求用户为数据定义参数似然。这在 FIML 应用于复杂样本调查数据时构成了挑战，因为需要加权，且观测单元的信息性分层和聚类使得难以指定数据似然的真实形式（Heeringa, West, and Berglund 2010）。我们应当指出，这些相同的设计特征也对基于复杂样本设计的缺失数据的多重插值方法构成了挑战（参见第 4 章）。

### 1.4.4 期望-最大化算法

期望-最大化（EM）算法（Little and Rubin 2002）是另一种可用于缺失数据问题以生成 ML 估计的工具。与 FIML 方法类似，EM 方法要求完整数据的参数似然函数。EM 采用迭代两步（期望和最大化）方法来数值推导参数的 ML 估计。算法的 E 步将缺失值替换为当前迭代下分布模型估计的期望，并构建相应的充分统计量/完整数据对数似然函数。然后 M 步最大化完整数据似然，以获得模型参数的更新估计。这个 E 和 M 循环重复进行，直到模型参数收敛。如果分析问题的完整数据被假设服从多元正态分布 MVN(μ,Σ)，则可以使用 PROC MI 中的 EM 语句来计算均值和协方差参数的最大似然估计。估计的均值向量和协方差矩阵可以通过 PROC MI 中 EM 语句的 OUTEM= 选项输出到用户指定的文件。还可以输出一个“完成”的数据集，其中缺失值被 EM 对其期望值的估计所替换。但是，需要注意的是，如此生成的“插值”数据集未考虑两个变异来源：1) 真实值围绕其期望的变异性（残差变异）和 2) 估计期望值所固有的插值变异性。这两个变异来源在对缺失数据问题进行适当的 MI 处理中得到体现。EM 确实在 PROC MI 中发挥着重要作用，因为 EM 生成的完成数据集作为迭代 MCMC 多重插值程序的起始值矩阵。

### 1.4.5 缺失值的单次插值

在分析前处理项目缺失数据的常见方法是对缺失值进行单次插值，从而创建一个“完整”的数据集。事实上，科学公共使用数据集通常会发布一个单次插值的值来替换关键变量上的缺失数据。或者，数据用户也可以选择使用既定的随机插值方法（如热甲板、回归插值或预测均值匹配（Little and Rubin 2002））自行进行单次插值。除非插值仅用于为一个否则近乎完整的变量填补少量缺失值，否则不鼓励使用均值、中位数或众数值插值等程序。

单次插值数据集的一个优点是，它被“完成”，缺失值被插值所替换。只要插值技术是多变量的，并且保留观测数据中的随机特性，单次插值可能解决 MAR 缺失数据的潜在偏差。另一方面，对单次插值数据集进行标准分析的一个重要缺点是，它排除了充分反映项目缺失数据插值所归因的方差的估计和推断。Rao and Shao (1992) 提出了一种用于



基于单次插补数据集估计方差并为估计值开发置信区间。最近，Kim (2011) 提出了分数插补法，该方法也能够从插补数据中进行方差估计和推断。截至撰写本文时，这两种方法均未在 SAS 过程实现。

### 1.4.6 多重插补

在许多实际问题中，这是一种强健且灵活的选择，也是本书的主要关注点：在 MI 框架内处理缺失值以进行估计和推断。该方法包含三个步骤：1) 使用 PROC MI 构建插补模型并插补缺失数据，2) 使用标准 SAS 过程（假设数据同分布独立分布或来自简单随机样本）分析完整数据集，或使用 SURVEY 过程分析来自复杂样本设计的数据，以及 3) 使用 PROC MIANALYZE 分析前两个步骤的输出。该框架可以处理多种类型的缺失数据模式和分析模型，在我们看来，它是处理大多数缺失数据问题的首选方案。

PROC MI 中提供的众多方法和选项反映了 MI 理论和实践发展的历史顺序。某些方法专门针对特定的缺失数据模式开发（例如，MONOTONE），而其他方法则假设感兴趣变量具有特定的联合分布（例如，用于多元正态数据的 MCMC）。在过去的几年中，分析人员经常面临这样的实际问题：数据模式或分布不符合可用多重插补工具的确切理论假设。例如，缺失观测值较少的变量可以先进行插补，以将一般化的缺失数据模式转换为单调缺失数据问题。为多元正态数据设计的 MCMC 方法会被应用于一组分类变量或分类变量与连续变量混合向量的一般化缺失数据模式。虽然其中许多 MI 实践仍然可用，但 PROC MI 的新发展现在提供了一种更简单、更好的方法。例如，我们认为新引入的 FCS 方法优于 MCMC，用于包含分类变量和连续变量混合的多元问题的多重插补。为了全面介绍 SAS 在 MI 方面的功能，在全文中我们将尝试涵盖 PROC MI 中可用的所有常见方法——新旧方法——但在有多种替代方案可用时，我们将明确指出我们认为的当前最佳实践。

## 1.5 书籍章节大纲

第 1 章介绍了插补缺失数据的主题以及在分析带有缺失数据的数据集时出现的问题。它概述了缺失数据发生的方式和原因，并介绍了使用多重插补来处理缺失数据问题。它还介绍了后续章节中将出现的示例。

第 2 章详细介绍了插补，重点介绍多重插补方法。它通过概述模型规范、插补方法、MI 数据集分析以及 MI 估计和推断的一般框架，说明了如何实施多重插补。本章介绍了一般插补算法以及 MI 和 MIANALYZE 过程的公式。第 2 章还简要介绍了 PROC MI 和 PROC MIANALYZE，并讨论了 MI 过程中使用的常见 SAS 过程。

第 3 章概述了在 SAS 中规划和实施多重插补分析的一般逐步方法。本章末尾介绍了 MI 过程的一个简单示例，作为后续章节中描述的更复杂应用的前奏。

第 4 章概述了复杂样本设计数据多重插补中涉及的特殊问题。它讨论了复杂样本数据下的变化，并提供了一个比较示例：天真插补（在插补步骤中忽略设计）与在插补模型中包含复杂样本设计特征的插补形成对比。

第 5 章介绍连续变量的插补。本章中的每个示例都包括特定插补方法的统计基础简要概述；多重插补三步过程的演示，包括在 PROC MI 和 PROC MIANALYZE 中使用适用选项和诊断；以及对过程每个步骤输出的解释。

第 6 章重复了第 5 章描述的过程和步骤，但重点介绍分类（类别）变量的插补。

第 7 章介绍了两个典型的“现实世界”缺失数据问题及其分析的多重插补选项的案例研究。第一个示例基于健康与退休研究（HRS），对缺失数据问题的完整病例分析和 MI 处理进行了比较。第二个案例研究展示了基于临床试验的纵向数据多重插补，该试验关注抗癫痫药物对癫痫发作的影响。

第 8 章包括从完整数据集分析中准备可供 PROC MIANALYZE 读取的输出数据集的示例。本章介绍了可供 PROC MIANALYZE 使用的各种估计值、参数和协方差输出数据集的详细信息，并包括使用多种回归过程的示例。

本书的作者页面包括书中应用示例使用的 SAS 代码和 SAS 数据集，以及常见问题解答、参考文献和其他资源及更新，供使用 SAS 多重插补过程的数据分析人员参考。

## 1.6 分析示例概述

在第 4 章至第 7 章中，我们介绍了多重插补在各种数据集、插补方法和分析技术方面的多种应用。表 1.1 是概述示例的摘要网格，包括关于多重插补三步过程的信息。每个示例的详细信息包括章节/示例编号、数据集名称和特征、缺失数据模式、插补变量类型、插补方法、插补中使用的变量类型以及 MI 过程中第二步使用的分析过程。

### 表 1.1：第 4 章至第 7 章完整多重插补示例概述

| 章节/示例编号 | 数据集/设计特征 | 缺失数据模式 | 插补变量类型 | 插补中使用的变量类型 | 使用的插补方法 | 应用于插补集的分析技术 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 4.1 | NHANES 2009–2010/复杂样本设计 | 单调连续 | 混合 | 单调 | | 设计；子总体均值 (PROC MEANS/ |
| 5.2 | 大联盟棒球运动员薪水 (1992)/标准 | 任意 | 连续 | 连续 | MCMC | 线性 (PROC |
| 5.3 | NHANES 2009–2010/复杂样本设计 | 单调连续 | 混合 | 回归 PMM | | 设计；特定子总体均值 (PROC SURVEY |
| 5.4 | NHANES 2009–2010/复杂样本设计 | 任意 | 连续 | 混合 | FCS 回归 | 设计；线性 (PROC SURVEY |
| 6.2 | 心肌梗死/标准 | 单调分类 | 混合 | 逻辑回归 | | 频数 (PROC |
| 6.3 | NCS-R/复杂调查设计 | 任意 | 分类 | 混合 | FCS 逻辑回归，FCS 判别函数 | 设计；频数 (PROC SURVEY |
| 6.4 | | | | | FCS 逻辑回归 | |
| 7.1 | NHANES 2009–2010/复杂样本设计 | 任意 | 分类 | 混合 | 带逻辑回归的多步 MCMC 单调 | 设计；逻辑 (PROC LOGISTIC) |
| | HRS 2006/复杂样本设计 | 任意 | 混合 | 混合 | FCS 逻辑回归，判别函数，回归 | 设计；逻辑 (PROC LOGISTIC) |
| 7.2 | 临床试验癫痫发作数据/标准纵向数据 | 任意 | 连续 | 混合 | FCS PMM | 泊松回归 重复测量 GENMOD |

### 表 1.2：来自第 8 章为 PROC MIANALYZE 创建输出数据集的概述

| 章节/示例编号 | 数据集/设计特征 | 缺失数据模式 | 插补变量类型 | 插补中使用的变量类型 | 使用的插补方法 | 用于为 PROC MIANALYZE 创建输出数据集的分析过程 |
|---|---|---|---|---|---|---|
| 8.2 和 8.3.1 | MLB 棒球运动员薪水 (1992)/标准 | 单调连续 | 混合 | MCMC | 线性回归 (PROC | |
| 8.2 和 8.3.2 | MLB 棒球运动员薪水 (1992)/标准 | 单调连续 | 混合 | MCMC | 线性回归 (PROC MIXED | |
| 8.4 和 | | | | | 设计 | |



| NCS-R/复杂样本设计 | 任意 | 类别 | 混合 | FCS 逻辑回归 | PHREG |

# 第 2 章：多重插补理论与方法简介

### 2.1 缺失数据多重插补方法的起源与特性
### 2.1.1 插补方法简史
### 2.1.2 为什么采用多重插补方法？
### 2.1.3 多重插补步骤概述
### 2.2 步骤 1—定义插补模型 16
### 2.2.1 选择纳入插补模型的变量
### 2.2.2 插补模型的分布假设
### 2.3 缺失值多重插补算法
### 2.3.1 多重插补算法的一般理论
### 2.3.2 单调缺失数据模式的方法
### 2.3.3 任意缺失数据模式的方法
### 2.4 步骤 2—对 MI 完成数据集的分析
### 2.5 步骤 3—对多重插补数据集的估计与推断
### 2.5.1 多重插补—描述统计量和模型参数的估计量与方差
### 2.5.2 多重插补—置信区间
### 2.6 用于多变量推断的 MI 过程
### 2.6.1 多参数假设检验
### 2.6.2 线性假设检验
### 2.7 需要多少次多重插补重复？
### 2.8 小结

### 2.1 缺失数据多重插补方法的起源与特性
### 2.1.1 插补方法简史

条目缺失数据长期以来一直被视为数据分析人员的一个问题。早期解决缺失数据问题的方法针对感兴趣变量的特定分布和缺失数据模式。例如，Buck（1960）的方法为多元正态变量向量中每种缺失观测模式引入了条件均值插补。

将插补作为处理缺失数据的一种统计技术得到广泛正式认可，可能源于国家研究委员会（NRC）不完整数据专题小组。关于插补概念和理论的最早论文许多发表在该小组于1985年制作的三卷本出版物中（Madow 和 Olkin 1983）。在整个1980年代，统计学家继续就插补方法进行研究和发表（Kalton 1983；Rubin 1980；Sande 1983）。与本卷所述软件和方法特别相关的是，多重插补方法的引入极大地扩展了一般理论和方法（Rubin 1987）。尽管有这些进展，当时将插补方法引入统计实践是一个缓慢的过程，绝非普遍。

在1980年代中期之前，大多数数据分析人员接受的做法是明确将值标记为缺失（例如，SAS中数值数据的“.”符号），但在实际数据分析中除了分析完整数据病例外不采取任何纠正措施。在1980年代，美国和加拿大的主要联邦调查计划在回归插补和热甲板插补等基本插补方法的开发和应用方面处于领先地位。在美国，收入和计划参与调查（SIPP）等计划推动了插补方法的发展，这些计划需要收集许多受显著条目缺失数据率影响的财务变量。到1990年代初，主要调查数据集中条目缺失值的大规模通用插补已成为一种常见且被接受的统计实践。

在1990年代并延续至今，对解决调查及其他统计调查中日益庞大和复杂的缺失数据问题的实用方法的需求，导致接下来二十年新理论工作爆炸式增长，其中大部分集中在多重插补方法上（van Buuren 2012）。

在插补理论这些进步的背景下，用于条目缺失数据多重插补的通用过程（PROC MI）和插补数据集统计分析（PROC MIANALYZE）被引入 SAS 和其他主要统计软件系统。今天，尽管多重插补起源于大型复杂调查中的缺失数据问题，MI 技术和软件正被应用于涉及缺失数据的广泛统计问题（Reiter 和 Raghunathan 2007）。

如第 1 章所述，SAS 中的多重插补是统计分析中处理缺失数据的三步过程。在 SAS 中：

- 1. 分析人员为数据定义多元“插补模型”，并在该模型下使用 PROC MI 对原始数据集中的缺失值独立插补 m=1,...,M 次，生成 M 个完整的分析数据集“重复”版本。
- 2. 然后使用 SAS 中的标准或 SURVEY 过程（例如，PROC MEANS/SURVEYMEANS、PROC REG/SURVEYREG 等）分析每个 M 个完成的数据集并输出结果。
- 3. PROC MIANALYZE 输入 M 个单独分析的结果，并应用多重插补公式生成感兴趣的描述统计量或模型参数的估计量、标准误、置信区间和检验统计量。

本章提供了中级水平的多重插补理论与方法介绍，我们认为这些内容对 SAS 用户最为相关。有兴趣了解 MI 更详细理论综述的读者，请参阅 SAS/STAT 文档中的第 56 章（PROC MI）和第 57 章（PROC MI ANALYZE），或参阅该主题的众多优秀出版著作之一（Allison 2001；Rubin 1987；Schafer 1997；van Buuren 2012）。

### 2.1.2 为什么采用多重插补方法？

没有一种插补方法或统计建模技术对所有形式的缺失数据问题都是最优的。如第 1 章所述，统计分析中处理缺失数据的方法至少有六种通用方法：

- 1. 进行完整病例分析，忽略有缺失数据的病例（SAS 中的列表删除默认值）；
- 2. 采用完整病例加权以补偿缺失数据；
- 3. 采用全信息最大似然方法分析数据；
- 4. 使用 EM 算法分析不完整数据（Allison 2001；Little 和 Rubin 2002）；
- 5. 使用确定性或随机方法（如均值/众数插补、回归插补、预测均值匹配、最近邻方法或热甲板）对缺失值进行单次插补（有关全面综述，请参见 Kalton 和 Kasprzyk [1986] 以及 Little 和 Rubin [2002]）；
- 6. 开发条目缺失数据的多重插补，并在分析中采用 MI 估计和推断。

由于本卷的主要目的是指导数据用户了解使用配对 PROC MI 和 PROC MI ANALYZE 过程进行多重插补的 SAS 功能，我们不会深入探讨这些缺失数据方法的特定和比较特性。相反，我们将读者引向文本或扩展参考文献列表中识别的众多优秀参考文献。我们认为，条目缺失数据多重插补方法的优势在于设计良好并正确实施的 MI 方法的以下属性：

**MI 基于模型。** 它确保插补过程的统计透明性和完整性。为确保分析的稳健性，插补模型应比将使用插补数据分析的分析模型更广泛（参见第 2.2 节）。支撑插补过程的模型通常是显式分布模型（例如，多元正态），但也可以使用插补模型为隐式的技术（例如，最近邻插补）获得良好结果。

**MI 具有随机性。** 它基于从缺失数据 Y<sub>mis</sub> 的预测分布中抽取的模型参数和误差项来插补缺失值。例如，在连续变量缺失值的线性回归插补中，条件预测分布可能为：\(\hat{Y}_{k,mis} = \hat{\beta}_0 + \hat{\beta}_{j \neq k} \cdot Y_{j \neq k} + e_k\)。在形成 Y<sub>k,mis</sub> 的插补值时，单个预测包含 \(\hat{\beta}\) 的多元抽取和 e<sub>k</sub> 从其各自估计分布中独立抽取。在热甲板、预测均值或倾向评分匹配插补中，Y<sub>k,mis</sub> 的供体值从同一热甲板单元格或缺失数据病例匹配“邻域”中的观测值随机抽取。

**MI 具有多变量性。** 它不仅保留每个单变量的观测分布特性，还保留插补模型中可能包含的众多变量之间的关联。需要注意的是，在数据随机缺失（MAR）假设下，保留的多变量关系是反映在观测数据 Y<sub>obs</sub> 中的那些关系。

**MI 采用多次独立重复** 插补程序，允许估计归因于插补缺失值的参数估计中的不确定性（方差）。这是除了已认可的变异性之外的变异性。





底层数据和由于抽样产生的变异性。

**MI 是稳健的**，对严格理论假设的轻微偏差具有抵抗力。没有任何插补模型或程序能完全匹配底层随机变量 Y 的真实分布假设，也无法完全匹配假设的缺失数据机制。实证研究表明，如果必须放宽支撑 MI 的更高要求的理论假设，对数据的应用仍能产生有效且稳健的估计和推断（Herzog and Rubin 1983）。

**MI 在实际统计应用中非常易用**，这一实用特性在过去十年中因 MI 程序被引入 SAS 和其他主要统计软件系统而得到极大增强。

暂且不论其理论优雅性与贝叶斯推断复杂理论的关联，多重插补（multiple imputation）的概念由 Rubin（1987）提出，很大程度上是为了满足一种可应用于包含多种变量类型的大型数据集的稳健方法的需求。此外，他认识到，在大多数情况下，“数据插补者”和“数据分析者”可能是不同的个人，他们对数据收集设计和缺失数据过程所掌握的信息层次各不相同。Rubin 寻求一种程序，使“插补者”能够充分利用可用数据和复杂的插补程序，同时让“数据分析者”拥有一个简单的过程来分析插补数据并获得稳健的统计推断。

对多重插补方法最有效的批评（Fay 1996; Kim et al. 2006）集中于这样一种观念：插补者用于插补的统计模型可能与随后使用多重插补数据的许多数据分析者感兴趣的数据模型大相径庭。例如，在开发项目缺失数据的多重插补时，插补者可能未能在其插补模型中包含一个重要的分析变量。或者，他/她可能在两个变量（例如，身高和体重）之间假设存在线性关系，而实际上该关系是非线性的。插补者还可能未能将插补模型中变量之间在分析上重要的交互作用或调节效应纳入其中。取决于这些遗漏效应的强度以及所涉变量的缺失数据量，基于插补数据的统计分析可能会受到估计和推断偏差的影响。在第 2.2 节和全书中，我们将提供关于如何避免 MI 方法中此类已知陷阱的指导。

总之，对于本书所涵盖类型的一般缺失数据问题，PROC MI 和 PROC MIANALYZE 提供了一个用户友好的平台，用于进行基于理论、经过实证检验且能够生成稳健统计推断的多重插补分析。

## 2.1.3 多重插补步骤概述

多重插补（MI）不仅仅是一种插补缺失数据的技术。它也是一种用于获得从简单描述统计量到复杂多元模型参数的各种统计量的估计和正确推断的方法。如图 2.1 所示，SAS 中的完整多重插补分析可以组织为三个顺序步骤。

图 2.1：多重插补方法中的三个步骤（经 Heeringa, West, 和 Berglund 2010 许可改编）

- 不完整数据

- 1a. 插补模型

Data : \( Y = (Y_{mis}, Y_{obs}) \)
= \( (Y_{1obs}, Y_{1mis}, Y_{2obs}, Y_{2mis}, Y_{3obs}, Y_{3mis}) \)

Distribution : \( f(y \mid \theta) \)

- 1b. 插补缺失值

\( f(\hat{Y}_{mis} \mid Y_{obs}, \theta) \)

- 1c. 生成多重插补

\( \hat{Y}_{(1)} = (\hat{Y}_{mis(1)}, Y_{obs}) \quad \hat{Y}_{(m)} = (\hat{Y}_{mis(m)}, Y_{obs}) \quad \hat{Y}_{(M)} = (\hat{Y}_{mis(M)}, Y_{obs}) \)

- 步骤 2. 分析 M 个插补数据集

例如，\( f(Y_1 \mid Y_2, \theta^*) \)

- 步骤 3：MI 估计和推断。

合并步骤 2 的分析。

步骤 1 定义插补模型的变量和分布假设，并应用特定的 MI 算法生成缺失值的多重插补，并为插补过程的每次重复 m=1,...,M 输出一个完成的数据集。插补模型的变量和分布假设的定义主要由您（用户）负责。本章和后续章节中提供的指导和示例旨在帮助您就如何为您的缺失数据问题选择插补模型做出明智的决定。

SAS 用户对插补算法有多种选择。正如我们将学到的，用户指定的插补算法选择将取决于缺失数据的模式（单调、任意）、要插补的变量的类型（连续、二元、名义、有序）以及对插补模型中指定变量的多元分布性质的合理假设。PROC MI 将把完成数据集的多个副本作为“堆叠”文件输出，并添加 _IMPUTATION_ 变量以区分每个完成病例的重复分配。

步骤 2 输入由 PROC MI 生成的插补数据文件，并使用带有 BY _IMPUTATION_ 语句的 SAS 标准或 SURVEY 过程来独立分析每个 m=1,...,M 重复数据集。在此分析步骤中，一项关键活动是指定分析每次重复的估计统计量及其标准错误的适当输出。估计统计量和标准错误的输出数据集将是 PROC MIANALYZE（步骤 3）所需的输入。

在步骤 3 中，PROC MIANALYZE 输入前一分析步骤的参数估计和标准错误，并应用多重插补公式生成 MI 估计、标准错误、置信区间和假设检验统计量，以便对描述统计量或模型参数进行推断。

以下三个部分对 MI 过程的这三个步骤提供了中级介绍。

## 2.2 步骤 1—定义插补模型

插补项目缺失值的实际过程由插补模型控制，我们将其定义为可用于插补过程的变量集合 Y={Y1,...,Yp} 以及 Y 元素之间多元关系的分布假设 f(Y|θ)。

考虑来自国家健康和营养检查调查（NHANES）2009–2010 年医学检查部分（MEC）的一组三个变量，Y= {Y1=舒张压（mm Hg）；$Y_2$=年龄（岁）；和 $Y_3$=身体质量指数（kg/m$^2$）}。数据限制于年龄在 20 岁及以上的 NHANES 受访者（n=6,059）。未加权缺失数据率为舒张压（DBP）8.4%，身体质量指数（BMI）1%，并且在 NHANES 编辑后，每个病例都观察到了年龄。缺失数据的模式不是单调的。一种可能的插补模型是将所有三个变量都纳入插补过程，并假设这三个连续变量的联合分布为均值为 $\mu$、方差-协方差矩阵为 $\Sigma$ 的多元正态分布，即 $f(Y|\theta)$=MVN($\mu,\Sigma$）。在此分布模型下，可以使用 PROC MI 马尔可夫链蒙特卡罗（MCMC）方法（Schafer 1997）轻松执行舒张压和 BMI 缺失数据的多重插补。在此插补模型下进行的插补可用于平均舒张压 $\mu_1$ 或平均 BMI $\mu_3$ 的单变量 MI 估计，也可用于多元回归参数的 MI 估计，例如，舒张压对年龄和 BMI 的回归。

### 2.2.1 选择插补模型中要包含的变量

插补模型中要包含的变量的选择不应仅限于具有项目缺失数据的变量或预计在后续分析中使用的变量。作为一般经验法则，MI 分析的插补模型中包含的变量集合应比分析模型所需的变量集合大得多且范围更广。例如，如果年龄和 BMI 是舒张压分析模型中选定的预测变量，那么舒张压和 BMI 项目缺失数据的插补可能包括许多其他变量，如性别、种族/族裔、婚姻状况、身高、体重、收缩压等等。如果年龄与舒张压的关系不是线性，则用于插补缺失血压测量值的回归模型可能同时包含年龄的线性项和二次项。如果性别调节年龄对舒张压的影响，则年龄和



性别应包含在归因模型中。显然，使用调查数据集中每个可能的变量来定义归因模型并执行多重归因是不可行的。基于Schafer (1999)和van Buuren (2012)的建议，选择包含在归因模型中的变量的一些实用指南如下：

- 1. 包含所有关键分析变量：（因变量：\(Y_1\) 和自变量：\(Y_2\)）
- 2. 包含与分析变量相关或关联的其他变量：（\(Y_3\)）
- 3. 包含预测分析变量上项目缺失数据的变量：（Z）

未在归因模型中包含一个或多个分析变量（\(Y_1\) 和 \(Y_2\)）可能导致后续MI估计和推断中出现偏差。包含作为分析变量良好预测器的其他变量（\(Y_3\)）可提高项目缺失数据归因的精度和准确性。在假设项目缺失数据为MAR的前提下，纳入与具有缺失数据的变量相关并预测响应倾向的变量（Z）将减少与项目缺失数据机制相关的偏差。

对于多重归因，基于大量实证工作和模拟测试，给从业者的一般建议是：“存疑时，在归因模型中包含更多变量更好。”

### 2.2.2 插补模型的分布假设

定义缺失数据问题中共同考虑的变量之间关系的统计模型是所有归因方法的关键。在某些归因方法（如热甲板归因）中，模型隐含在程序的机制中。其他归因方法基于完整数据Y中元素之间多元关系的显式概率模型，\(f(Y|\theta)\)。在多重归因方法的理论讨论中，广泛归因变量集合的联合分布多元模型的便捷选择可能是多元正态（连续）或多项式（分类）。如第2.3节所述，PROC MI中的几个归因选项明确假设归因变量遵循这些标准多元数据模型之一。其他程序（如完全条件规范（FCS）方法）不会为数据指定分布模型，而是使用迭代模拟来近似涉及变量类型混合和任意缺失数据模式的问题中复杂且未知的分布。

## 2.3 缺失值多重插补的算法

一旦用户定义了归因模型，即使用归因算法生成m=1,...,M个已完成的数据集，其中缺失值Ymis已被归因。在本卷中，数据集的m=1,...,M个独立归因版本称为重复。

### 2.3.1 多重插补算法的一般理论

缺失数据多重归因方法的理论发展植根于统计推断的贝叶斯框架。在此框架内，数据集中归因缺失值Ymis的任务等同于从缺失数据的后验预测分布中随机抽取一个归因值，我们将其表示为f(Ymis|Yobs;θ)，其中θ是参数向量（例如，μ,Σ）或这些参数的函数（例如，回归参数β, σy,x），这些参数唯一定义了缺失值的此预测分布。幸运的是，对我们大多数人来说，在实际应用多重归因方法时不需要成为贝叶斯推断专家。然而，拥有一个简单的概述以了解在SAS PROC MI包含的各种MI技术下，这个“后验预测分布”实际上是如何推导或模拟的，是很有用的。

为避免术语混淆，从本点开始，我们将后验预测分布称为缺失数据值的预测分布。检查此分布的记号符号f(Ymis|Yobs, θ)，我们看到该分布是我们观测数据Yobs和分布参数θ的函数。为Ymis归因缺失值的过程要求我们首先推导预测分布f(Ymis|Yobs, θ)——标记为“后验”或“P”步骤——然后从预测分布中随机抽取归因值，Yi* ≈ f(Ymis|Yobs, θ)。从Ymis的预测分布中绘制随机变量以填充数据中的缺失值，在归因过程中称为归因或“I”步骤。在许多归因程序中，从预测分布生成“抽取”的过程基于回归函数（线性、逻辑、判别函数）的熟悉预测，这些预测根据缺失值与其他观测协变量的预期关系来归因缺失值。

我们上面已经注意到，预测分布f(Ymis|Yobs, θ)是我们观测数据Yobs和分布参数θ的函数。然而，数据Yobs，如同任何基于数据样本的统计推断问题一样，其参数θ的值必须被估计或推导。归因过程中的P步骤也是如此。在估计和推断的贝叶斯框架中，这些分布参数（例如，多元正态的θ={μ, Σ}）被假设具有先验概率分布g(θ)。观测数据用于更新我们关于真实θ可能值的信息，以产生参数的新后验分布p(θ|Yobs)。要执行归因过程中的P步骤，有必要精确推导θ的此后验分布，或通过迭代计算过程以某种方式密切模拟它。如果完整数据分布f(Y|θ)和先验分布g(θ)的形式已指定，则参数的后验分布形式通常可以通过基于贝叶斯规则的公式推导：

$p(\theta | Y_{obs}) = \frac{f(y|\theta) \cdot g(\theta)}{\int f(y|\theta) \cdot g(\theta) \cdot d(\theta)}$

PROC MI中的单调方法（连续Y的线性回归、二元和有序Y的逻辑回归、名义分类Y的判别函数方法）一次归因一个变量。这三种单调方法中每一种的算法都基于缺失数据预测分布中参数后验分布的已知表达式来归因缺失数据。详情请参见SAS/STAT PROC MI文档。

在缺失数据问题是多元的、具有任意缺失值模式且可能包含不同类型变量（连续、名义、二元、有序）的常见情况下，分析上难以或不可能评估联合后验分布\(p(\theta|Y_{obs})\)的真实表达式。在这种情况下，统计学家已经设计了迭代模拟技术，使我们能够近似从分析上难以处理的复杂联合后验中抽取样本。PROC MI MCMC方法就是这样一种算法，用于模拟任意数据模式的联合后验\(p(\theta|Y_{obs})，其中假设底层完整数据遵循多元正态分布。FCS方法使用从条件分布（连续Y的线性回归或预测均值匹配、二元和有序Y的逻辑回归、名义分类Y的判别函数方法）中抽取的迭代序列，来模拟一组混合分布类型变量的参数高度复杂联合后验分布的抽取。

总之，根据缺失数据的模式和变量类型，PROC MI提供了三类主要方法来生成多重归因。如果缺失数据的模式是单变量或单调的（图2.2），则单调选项是首选方法。对于任意多元缺失数据模式（图2.3），选择在于MCMC或FCS方法。表2.1根据缺失数据的模式和正在归因的变量类型，总结了SAS（v9.4）中可用的方法。





| 缺失数据模式 | 变量类型 | 方法 |
| :--- | :--- | :--- |
| 单调 | 连续 | 线性回归，预测均值匹配倾向得分 |
| | 二元/有序 | 逻辑回归 |
| | 名义 | 判别函数 |
| 任意 | 连续 | 具有连续协变量：MCMC 单调方法 MCMC 全数据插补 |
| | 连续 | 具有混合协变量：FCS 回归 FCS 预测均值匹配 |
| | 二元/有序 | FCS 逻辑回归 |
| | 名义 | FCS 判别函数 |

以下各段将概述这些算法在不同类型变量中的应用。

### 2.3.2 单调缺失数据模式的方法

PROC MI 用于单调缺失数据多重插补的算法涉及一组非迭代步骤，以生成 Y_mis 的每个 m=1,...,M 次重复插补。为概述算法中的步骤，我们将使用图 2.2 中所示的符号和缺失数据模式，其中 Y={Y1, Y2, Y3, Y4, Y5}。在图 2.2 中，Y1 和 Y2 显示为完全观测——这两个变量没有缺失值。从左到右在有序数据数组中移动，其余变量的缺失数据量不断增加，且缺失数据始终是嵌套的，因此每当 Y3 缺失时，Y4 和 Y5 也缺失。同样，任何在 Y4 上缺失值的病例也缺失 Y5。

### 图 2.2 单调多变量缺失数据模式

| 观测 | Y1 | Y2 | Y3 | Y4 | Y5 |
|---|---|---|---|---|---|
| 1 | | | ? | ? | ? |
| 2 | | | | ? | ? |
| 3 | | | | | ? |
| 4 | | | | | ? |
| 5 | | | | | ? |

在此示例中，单调模式中的插补序列因此从插补 Y3 的缺失值开始。

在插补缺失 Y3 的 P 步骤中，将利用 Y3 的观测值与 Y1 和 Y2 的相应观测值之间的关系来估计预测分布 p(Y3,mis|Y1,Y2, θ3) 的参数。预测分布及待估计参数将取决于 Y3 的变量类型。PROC MI 将使用线性回归或预测均值匹配（连续）、逻辑回归（二元或有序分类），或判别函数方法（名义分类）来估计预测分布。例如，如果 Y3 是连续标度变量，则默认预测分布是 Y3,obs 对 Y1、Y2 的线性回归，参数为 θ3 = {β—线性回归系数向量，以及 σ^2 残差方差}。为确保所有变异性来源都反映在 Y3,mis 的插补中，预测分布 p(Y3,mis|Y1,Y2, θ3) 的参数值将从其估计后验分布 p(θ3| Y1,Y2) 中随机抽取。

### 线性回归

在 PROC MI 中，当指定单调（或 FCS）插补方法时，连续变量的默认插补方法是线性回归。这里我们将说明单调缺失数据模式的 P 步骤和 I 步骤。在 FCS 中，P 步骤和 I 步骤类似，仅做微小调整以适应算法的迭代周期。

假设示例中的 $Y_3$ 是带有缺失值的连续变量。MONOTONE 方法将首先使用标准模型对 $Y_3$ 的观测值进行回归，自变量为更完全观测的 $\{Y_1, Y_2\}$：

```
$Y_3 = \beta_0 + \beta_1 Y_1 + \beta_2 Y_2 + \varepsilon$
```

回归将产生回归参数的当前估计值，\(\hat{\beta} = \{ \hat{\beta}_0, \hat{\beta}_1, \hat{\beta}_2 \}\)，以及残差方差 \(\hat{\sigma}^2_3\)，还有 $V_3$，即 $Y_3$ 对 $Y_1$ 和 $Y_2$ 回归中平方和交叉积（SSCP）矩阵的逆。这些回归估计值定义了回归模型参数的后验分布。

基于回归模型参数的估计后验，**I 步骤**插补“抽样值” $Y_3^*$。此插补的第一步是从联合后验分布中抽取随机参数值。首先，从其后验分布中抽取残差方差的值（假设非信息性先验）：

```
\(\sigma^2_{*j} = \hat{\sigma}^2_j (n_j - k - 1) / g\)
```

- 其中：
  - \(n_j\) = 正在插补的变量的非缺失值计数；
  - \(k\) = 模型中的参数数量（不包括截距）；
  - \(g\) = 来自中心卡方分布 \(\chi^2_{n_j-k-1}\) 的随机抽样值

在插补 $Y_3$ 缺失值的示例中，$j$ 为 3 且 $k=2$。在抽取的 \(\sigma^2_{*j}\) 值条件下，从其条件后验分布中抽取回归参数：

```
\(\beta_* = \hat{\beta} + \sigma_{*j} \sqrt{V}^{-1} Z\)
```

- 其中：
  - \(\sqrt{V}\) = \(V = (X'X)^{-1}\) 的 Cholesky 分解（平方根）中的上三角矩阵；且
  - Z = k + 1 维独立正态 N(0,1) 变量向量。

最后，Y3 缺失值的实际插补值从回归方程中得出：

```
Y3* = β0* + β1* Y1 + β2* Y2 + zσ*3
```

- 其中：
  - z = 标准正态 N(0,1) 变量的随机抽样值。

然后算法将转向 Y4 的 P 步骤，使用线性回归、逻辑回归或判别分类来定义 p(Y4,mis|Y1,Y2,Y3,obs, Y4,obs, θ4)。将使用 Y4 对应预测分布的抽样值来创建插补值 Y4*。

此单调序列的插补将通过将针对 Y4,mis 描述的过程应用于第五个也是最后一个变量 Y5,mis 的缺失值来结束。

序列中的每个步骤都是对单个变量的单变量插补，该变量以单调模式中更完全观测的变量为条件。

### 预测均值匹配

预测均值匹配（PMM）是 PROC MI 中用于插补连续变量缺失值的一个选项。PROC MI 用于插补连续变量的预测均值匹配方法采用与上述线性回归方法相同的初始步骤；然而，I 步骤不同。使用我们插补连续 Y3 缺失值的示例，回归参数的抽样值用于为每个病例构建 Y3 的回归预测。

数据集将根据缺失和观测病例的 Y3 回归预测进行排序。每个缺失值的“邻域”由回归预测最接近的观测病例集合定义。然后，通过抽取并替换其预测值“邻域”中的观测值来插补每个 Y3 缺失值。用于选择随机供体的邻域大小由插补者控制。PROC MI 的默认设置是从最近的 K=5 个病例中选择插补供体。请注意，对实际观测值的随机抽取可确保插补值位于实际观测值的范围内。用于连续变量预测均值匹配插补的此算法也是 FCS 方法的一个选项。

### 逻辑回归

逻辑回归方法用于 MI 单调和 FCS 方法中，以插补二元或有序分类变量。在此模型下插补缺失值的实际过程遵循与上述线性回归方法类似的 P 步骤、I 步骤序列。在 P 步骤中，将逻辑回归应用于因变量（例如，我们五变量示例中的 Y4）的观测值和观测预测变量（例如，Y1、Y2、Y3），从而得到缺失值属于二元或有序分类变量每个类别的概率的拟合逻辑模型。为举例说明，假设 Y4 是取值为 (0,1) 的二元变量。带有 DESCENDING 选项的拟合 Logit 模型对 Y4 =1 的概率的 Logit 进行建模。拟合模型为：

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_51_0.png)

拟合逻辑回归模型产生逻辑回归参数 β={ β0,β1, β2, β3} 和参数协方差矩阵 V 的估计值。与线性回归一样，假设逻辑回归参数的后验分布为多元正态分布，并根据以下内容从该后验分布中进行随机抽取：

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_51_1.png)





其中：
\(\sqrt{V} = \text{协方差矩阵对 } \hat{\beta} \text{ 的 Cholesky 分解（平方根）的上三角矩阵；且}\)

\(Z = k+1 \text{ 维独立正态 } N(0,1) \text{ 变量向量。}\)

为完成用于插补二元变量缺失值的 P-步骤，反 logit 变换使用绘制的 \(\beta_*s\) 值计算：

\(p(Y_4 = 1) = \frac{\exp(Y_{j<4}\beta_*)}{1 + \exp(Y_{j<4}\beta_*)}\)

在 I-步骤中，从均匀 (0,1) 概率分布中绘制的随机数用于确定插补类别（例如，二元 \(Y_4\) 的 \(Y_4=1\) 或 \(Y_4=0\)）。要理解此过程，请考虑自我报告的 2 型糖尿病状态二元指标的示例。假设 P-步骤逻辑回归模型预测缺失值的“是”响应概率为：p(Yes)=0.12。如果用于插补缺失观测值的绘制 U(0,1) 随机数为 u=0.73，由于随机抽取值大于预测概率（u > p(Yes)，则将“否”值插补到该病例。如果相反，随机数抽取为 u=0.08，则随机数小于或等于预测概率，将插补“是”值。在 MONOTONE 和 FCS 方法（下文讨论）的应用中，逻辑回归插补方法是用于插补二元和有序变量缺失值的技术。

此处针对二元变量说明的过程可轻松扩展到 K>2 水平的有序变量。

## 判别函数方法

在主要软件系统中，对于具有名义类别组 g=1,...,G（例如，劳动力状态）的分类变量 Yj 的缺失数据，通常使用两种方法之一进行多重插补：判别函数方法或基于广义（多项）logit 模型的方法。在单调和 FCS 方法下，PROC MI 使用判别函数方法来插补名义分类变量的缺失值。判别函数方法和广义 logit 方法均采用 P-步骤来模拟 Y 的多项后验分布的参数（组概率）。两种方法都将这些多项类概率与观察协变量向量 X={X1, ..., Xp} 相关联。判别函数方法对这些协变量要求更严格的一组分布假设。在每个类别组 g=1,...,G 中，观察协变量向量 Xg 被假设为近似多元正态，并且这些正态分布协变量的方差-协方差矩阵被假设在各组之间保持不变，即，所有组的 Σg=Σ。

给定病例的多元正态协变量向量，该病例缺失值的预测分布是多项分布，属于类别 g=1,...,G 的后验概率由以下公式得出：

```
p(Y_{i,mis} = g | x_i) = \frac{exp(-0.5 \times D^2_g(x_i))}{\sum_c exp(-0.5 \times D^2_c(x_i))}
```

其中
D^2_g(x_i) = 病例 i 和组 g 的平方距离判别函数值
= (x_i - \mu*_g)' \Sigma^{-1} (x_i - \mu*_g) \cdot 2log(q*_g)
其中：
x_i = { x_{i1},...,x_{ip} } 病例 i 的协变量向量;
\mu*_{g} = 组 g 中 X 的后验均值向量抽取值;
\Sigma^{-1} = X 的后验协方差矩阵抽取值（所有组共用）；和
q*_{g} = 组 g=1,...,G 成员资格的先验概率抽取值

在 PROC MI 中评估这些多项概率之前，必须从适当分布中抽取参数 Σ*、μ*g 和 q*g 的值。三次“抽取”的序列始于 Σ*，即常见 MVN 方差-协方差矩阵 Σ 的模拟后验值。通过 PCOV= 选项，PROC MI 提供两个选项。默认值（也即 PCOV=POSTERIOR）是从其后验分布中抽取 Σ* 的值，在 PROC MI 假设的非信息先验下，该分布为逆 Wishart 分布：

```
p(Σ | X) ~ W^-1 (n - G, (n - G)S),
where :
n = 总样本量;
G = 名义分类变量 Y 中的组总数;
和
S = 观察 Xs 的合并协方差矩阵的固定估计值,
= 1/(n - 1) Σ (n_g - 1)S_g
```

PCOV=FIXED 选项指定 Σ* 简单设置为从观察 X 值估计的固定值 S。

第二步是从各自的后验分布中抽取组特定均值向量的值。PROC MI 对这些组均值向量的值假设非信息先验。因此，每个组均值的后验分布为正态分布：

```
p(μ_g | Σ, x̄_g) ~ N[x̄_g, (1 / n_g) Σ_g]
```

请注意，这些抽取以先前抽取的 Σ* 值为条件。

接下来，PROC MI 计算或抽取属于组 g=1,...,G 的先验概率 q 值。PRIOR= 选项允许用户控制这些概率先验分布的规范。默认选项为 PRIOR=JEFFRIES，一种非信息 Dirichlet 先验（未显示）。

在完成 $\Sigma_*$、$\mu$ 和 q 的抽取后，判别函数插补方法使用上述公式估计每个缺失数据病例的组成员资格后验概率。在变量的 $G$ 个类别中，每个病例的这些后验概率之和将为 1.0。插补过程的剩余步骤是使用这些概率将缺失的 $Y$ 值分配给 $G$ 个名义组之一。与逻辑回归方法的情况一样，判别函数方法中的 I-步骤使用从 $U(0,1)$ 分布中进行的随机抽取。然后将此 $U(0,1)$ 随机数抽取与判别分类模型中的 $g=1,\dots,G$ 类别概率累积进行比较，以确定插补值 $Y^*$ 的类别。

## 倾向得分

PROC MI 还提供倾向得分选项（Schafer 1999）用于执行缺失数据插补。这是一种单变量方法，专为非常专业的缺失数据应用而开发。它不纳入或保留插补模型中变量之间的关联，因此我们认为不应推荐用于以多变量分析为最终目标的 MI 应用。出于此原因，我们鼓励分析人员使用 PROC MI 中可用的其他选项之一。

## 2.3.3 任意缺失数据模式的方法

在此，我们考虑更典型的数据上下文，其中插补模型是多变量的，包含各种类型的变量，并具有任意的缺失数据模式（图 2.3）。在这种“杂乱”的缺失数据模式下，精确方法不严格适用，多重插补软件的作者通常遵循三种一般方法之一。PROC MI 中提供了针对任意缺失数据模式的这三种方法中的每一种。

### 图 2.3：任意多变量缺失数据模式

| 观察 | Y1 | Y2 | Y3 | Y4 | Y5 |
|---|---|---|---|---|---|
| 1 | | | ? | ? | |
| 2 | ? | ? | | ? | ? |
| 3 | ? | | ? | | |
| 4 | | ? | | | |
| 5 | ? | | | ? | |

## 马尔可夫链蒙特卡罗 (MCMC) 方法：使用显式多元正态模型并应用贝叶斯后验模拟方法

生成任意缺失项数据模式插补值的第一种算法方法是为数据声明显式概率模型，并为参数 \(g(\theta)\) 声明先验分布（Schafer 1997）。连续数据的最早多变量多重插补程序版本（Schafer 1999）假设所有变量均服从多元正态分布 \(f(y|\theta)\)=MVN(\(\mu,\Sigma\))，并为参数 \(\mu\) 和 \(\Sigma\) 假设非信息或 Jeffreys 先验分布。在完整数据的情况下，后验分布 p(\(\mu,\Sigma\)|Y) 可根据贝叶斯法则推导。

然而，对于任意缺失数据模式，其中个别病例缺失 Y={Y1,...,Yp} 中变量的不同组合，相同的后验分布——现在仅以观察数据为条件——难以或不可能以封闭形式推导。PROC MI MCMC 全数据插补方法使用迭代马尔可夫链蒙特卡罗方法来模拟后验分布 p(\(\mu,\Sigma\)|Yobs) 的抽取。对于好奇的读者，Schafer (1999) 提供了 MCMC 算法的详细描述。在此，我们将用一般术语描述该算法。MCMC 算法涉及配对 I-步骤和 P-步骤的迭代序列。

### I-步骤

在每次模拟迭代（t=1,...,T）中，MCMC 算法从当前迭代的预测分布 \(f(Y^{(t+1)}_{mis} | Y_{obs}, \mu^{(t)}, \Sigma^{(t)})\) 中抽取插补值。插补逐个病例进行，考虑该病例的缺失变量模式。例如，预测



对于观察/缺失模式为 $Y_i=(Y_1, .., Y_3, .., Y_5)$ 的情况，其后验分布与 $Y_i=(Y_1, .., Y_4, Y_5)$ 的情况不同。为提高效率，MCMC 使用 SWEEP 算子（Goodnight 1979）——一种从 $\Sigma^{(t)}$ 估计线性回归参数的计算便捷方法——来推导模拟每种可能缺失数据模式的预测后验所需的条件分布。

### P-步骤

每次 I-步骤后，预测分布的参数值通过从完整数据后验 p($\mu, \Sigma | Y_{obs}, Y^{(t+1)}_{mis}$) 中抽样进行更新。

从理论上讲，如果允许 MCMC I-步骤/P-步骤对的链进行多次迭代，算法将收敛，使得缺失值的插值抽样能够模拟来自真实联合后验 p($Y_{mis} | \mu, \Sigma, Y_{obs}$) 的抽样。一旦经过足够的烧入迭代期，m=1,...,M 次重复可以被视为单插值链中一系列连续的系统抽样。另一种选择是使用 m=1,...,M 个并行链中的 MCMC 运行，并将多重插值的每次重复作为来自每个独立 MCMC 链的单次抽样获得。单链选项是 SAS 中的默认设置，但用户在应用 MCMC 方法时可以选择请求多链方法。

没有精确的检验方法来确定 MCMC 算法是否已实际收敛到联合后验分布。无论使用单链还是多链 MCMC，确保 MCMC 算法收敛所需的烧入期（或初始迭代周期）长度将取决于变量的数量以及缺失数据的比率和模式。PROC MI 默认设置为 NBITER=200，即 200 次烧入迭代。此外，SAS 提供了多种图形工具来评估 MCMC 算法的收敛性。迹线图允许用户将均值和方差的后验估计值与迭代次数进行绘图。这些图应显示，随着迭代次数的增加，M 次多重插值重复的后验均值和方差收敛到一个平稳分布。最终，如果达到收敛，绘制的后验均值和方差应随机变化。在足够多的烧入迭代后，后验均值和方差的迹线图不应在独立 MI 重复的迹线内部或跨迹线中表现出任何模式或趋势。自相关图将后验参数值的自相关作为迭代次数“滞后”的函数进行绘制。自相关图应显示滞后自相关的值下降，最终在零附近随机变化。

MCMC 算法假设插值模型中的底层变量服从多元正态随机变量，Y~MVN(μ,Σ)。对于高度偏态或以其他方式呈非正态分布的连续变量，PROC MI 目前允许用户指定变换（例如，针对服从对数正态分布的收入指标进行自然对数变换）。

PROC MI 还允许用户将 MCMC 假设强制应用于混合类型数据，然后使用插值后舍入将插值变量恢复到其原始测量尺度。例如，插值为 1.15 的二元变量将被舍入为“1”，而值为 1.73 的变量将被舍入为“2”。我们同意 Allison (2005) 的观点，不建议将 MCMC 与舍入技术结合用于插值分类变量。鉴于 FCS 方法可用于混合变量类型的插值，我们建议用户使用直接适用于变量类型的插值方法（回归、逻辑回归、判别函数方法）。

## 将任意缺失数据模式转换为单调缺失数据结构

处理任意缺失数据的第二种方法是，首先使用简单插值方法或 MCMC 后验模拟方法填充模型中缺失项数据比率非常低的变量的缺失值，从而将缺失项数据模式转换为单调模式。如果假设插值模型中的所有变量均为连续变量，则可以使用带有 MONOTONE 选项的 MCMC 方法来实现此方法。如前所述，真实单调缺失项数据模式的插值大大简化——简化为单变量的一系列插值。当广义缺失数据模式主要由一两个变量的缺失数据主导时，这种 MCMC 单调方法效果最佳。

请考虑表 2.2 中用于分析健康与退休研究（HRS）调查问题（关于过去两年内严重跌倒）所选变量的缺失数据。广义缺失数据模式主要由跌倒（4.5%）的缺失数据主导，体重（1.4%）的缺失率较低，关节炎（0.2%）几乎没有缺失数据，年龄和性别数据完整。在 MCMC MONOTONE 选项下，PROC MI 使用 MCMC 插值最少数量的缺失数据值，以将问题转换为单调缺失模式。随后可以使用非迭代单调回归或预测均值匹配插值来依次填充其余缺失值。本技术将在第 6 章的示例中进行说明。

表 2.2：2006 年 HRS 跌倒模型中包含变量的缺失项数据比率（n = 11,731 名年龄在 65 岁及以上的合格受访者）

| 变量 | 跌倒 | 年龄 | 性别 | 关节炎 | 体重 |
|---|---|---|---|---|---|
| 缺失比例 | 4.50% | 0.00% | 0.00% | 0.20% | 1.40% |

## FCS、序列回归和链式回归

FCS 方法是对大型连续、名义、序数、计数和半连续变量混合集进行任意缺失数据多重插值的第三种替代方案。FCS 方法也被称为序列回归算法（Raghunathan et al., 2001）或“链式方程”方法（Carlin, Galati, and Royston 2008; Royston 2005; van Buuren, Boshuizen, and Knook 1999）。这些算法均基于迭代算法。算法的每次迭代（t=1,...,T）都会逐个遍历插值模型中的变量序列，例如，如图 2.3 所示的 Y={Y1,Y2,Y3,Y4,Y5}。在每次迭代和每个变量中，都存在 P-步骤和 I-步骤。在 P-步骤中，使用插值模型变量的观察值和插值的当前（迭代 t）值来推导目标变量缺失值的预测分布。为了建模单个 Yk 的条件预测分布 f(Ỹ(k)(t) | Ỹ(jk)(t), θ(t))，PROC MI 使用上述用于单调缺失数据模式的相同回归或判别函数方法。也就是说，线性回归或基于回归的预测均值匹配（PMM）方法用于插值连续变量的缺失值，序数逻辑回归用于生成二元或序数分类变量的插值，判别函数方法用于名义分类变量。然后，通过从更新回归模型定义的预测分布中进行随机抽样生成更新的插值 Ỹk(t)。当序列中的最后一个变量被插值后，算法会再次循环遍历每个变量，重复回归估计和插值抽样步骤的链。循环的烧入迭代将持续进行，直到满足用户定义的算法收敛或系统默认值（即，PROC MI 中指定的 NBITER=x 次迭代或默认的 NBITER=10）。

在明确定义插值模型 f(Y|θ) 以及分布参数的适当先验分布 g(θ) 的前提下，该 FCS 算法在理论上将收敛到联合后验分布。由于序列回归方法从未明确定义 f(Y|θ)，因此必须假设后验分布确实存在，并且迭代算法生成的最终插值确实代表来自实际（尽管未知）联合后验分布的抽样。尽管生成的 FCS 插值的确切理论特性仍有些未知，但在大多数应用中，序列回归方法确实会收敛到稳定的联合分布。该算法生成的多元插值表现出合理的分布特性，并且经验上已被证明能产生与 EM 算法和贝叶斯后验模拟的精确方法（Heeringa, Little, and Raghunathan 2002）相当的结果。

## 2.4 步骤 2——MI 完整数据集的分析

虽然没有要求将 MI 分析步骤与估计和推断步骤分开，但对于大多数分析，SAS 选择将其拆分



这两个步骤。这为用户提供了最大灵活性，以使用现有的广泛SAS标准和SURVEY过程来进行分析。分析步骤的输入是由PROC MI生成的连接或“堆叠”数据集。分析师随后使用BY_IMPUTATION_语句指定标准或SURVEY过程语句，以独立分析每个m=1,...,M重复数据集。

在分析步骤中，一项关键活动（将在后续章节的示例中仔细介绍）是指定一个结构合适的输出数据集，其中包含分析中每个M次重复的估计统计量及其标准误。估计统计量和标准误的输出数据集将是PROC MIANALYZE（步骤3）所需的输入。第4至第8章提供了示例，说明如何确保SAS分析过程输出的参数估计值和方差/协方差矩阵格式正确，以便作为PROC MIANALYZE的输入。

## 2.5 第3步—多重插补数据集的估计与推断

一旦使用SAS过程分别分析多重插补数据集并将结果保存在输出文件中，完整MI分析的下一步是计算描述性统计量或模型参数的多重插补估计值及这些MI估计值的方差。随后，可以使用MI估计值和标准误来构建总体量或模型参数的置信区间。

许多主要软件系统都包含一对用于进行多重插补分析的程序——一个程序用于执行项目缺失数据的多重插补，另一个程序用于执行MI估计和推断。在SAS中，如前所述，这对程序是PROC MI和PROC MIANALYZE。尽管SAS支持MI分析中插补和估计/推断阶段的协调处理，前提是选择插补模型时需谨慎，但插补和估计阶段可以由不同人员分别执行（即，由数据生产者进行插补，由数据用户进行分析），或使用不同程序（例如，在IVEware [Raghunathan, Solenberger, and Van Hoewyk 2002]中进行插补，使用SAS过程分析已完成的数据重复，并在PROC MIANALYZE中进行MI估计和推断）。

### 2.5.1 多重插补—描述性统计量和模型参数的估计量与方差

根据Rubin (1987)，描述性统计量和模型参数的多重插补估计值是通过简单对插补算法的m=1,...,M次独立重复的估计值求平均来计算的：

```
\overline{\theta} = \frac{1}{M} \sum_{m=1}^M \hat{\theta}_m
```

其中：\hat{\theta}_m = 来自已完成数据集m=1,...,M的\theta估计值。

Rubin (1987)还证明，\overline{\theta}的相应多重插补方差被估计为每个重复估计的估计抽样方差的平均值（称为“内部”分量）与捕捉插补过程重复之间插补变异性的插补间方差分量的函数。

插补内方差分量计算为来自m=1,...,M个已完成数据集分析的\hat{\theta}_m的估计方差的平均值：

```
\overline{W} = \text{Within - imputation variance} = \frac{1}{M} \sum_{m=1}^M \hat{W}_m = \frac{1}{M} \sum_{m=1}^M var(\hat{\theta}_m);
```

其中：var(\hat{\theta}_m) 是MI重复m = 1,...,M的\hat{\theta}_m方差的估计值。

MI方差的插补间分量使用以下公式估计：

```
B = Between - imputation variance = \frac{1}{(M - 1)} \sum_{m=1}^{M} (\hat{\theta}_m - \overline{\theta})^2 .
```

然后使用Rubin的组合公式计算\(\theta\)的MI估计值的总方差：

var(\overline{\theta}) = \overline{W} + \left( \frac{M + 1}{M} \right) \times B

在应用于复杂样本调查数据时，用于生成重复估计值和标准误的分析步骤是使用SAS SURVEY过程执行的。每个重复估计值的估计抽样方差\(var(\hat{\theta}_m)\)是使用适当的Taylor Series或复制方差估计器计算的。

### 2.5.2 多重插补—置信区间

基于感兴趣参数的MI估计值及其方差，Rubin (1987)表明统计量：

t = \frac{(\theta - \overline{\theta})}{\sqrt{T}}

其中：T = var(\overline{\theta})

近似服从自由度等于以下值的Student t分布：

v_{mi} = (M - 1)\{1 + r^{-1}\}^2

其中：

r = \frac{(1 + M^{-1}) \times B}{\overline{W}}

该表达式中的因子r被称为“由于无应答导致的方差增加”。当估计\(\theta\)所需的变量没有缺失数据时，B（插补间方差）和r都将为零。

缺失数据对参数估计方差影响的相关度量是\(\lambda\)，即关于\(\theta\)的“缺失信息比例（FMI）”。无论插补模型和方法多么好，插补数据集永远无法达到完整、完全观察数据中本应存在的相同“统计信息”水平。基于多重插补方差估计器的内部分量和插补间分量的估计值，SAS中计算“缺失信息比例”如下：

\(\hat{\lambda} = \frac{r + 2(v_m + 3)}{r + 1}\)

该统计量衡量了相对于如果所有病例的所有数据值都实际被观察到时本应存在的完整信息，由于插补而损失的信息比例。由于缺失信息比例是特定估计值的内部方差和插补间方差的函数，因此它特定于该估计值。在单个回归模型中，一个估计参数\(\hat{\beta}_j\)的缺失信息比例可能与另一个参数\(\hat{\beta}_k\)的不同。如果单个变量y的缺失数据仅基于该同一变量观察值的分布进行插补，则估计均值\(\overline{y}\)的缺失信息比例将等于y的缺失数据率。然而，更一般地，当用于插补y的模型以其他相关变量的观察值为条件时，插补借助多变量关系的力量，损失的信息比例将降低，使得\(0 < \hat{\lambda} <\) y的缺失数据率。

MI置信区间用于总体统计量或参数值的独特特征是Student t分布的自由度确定。在实际问题中，当完整数据分析的自由度\(v_0\)较小且缺失数据比例也较小时，计算出的MI自由度近似值\(v_{mi}\)可能大于\(v_0\)——这在理论上是不可能的。当独立样本观测数n较小，或在复杂样本数据设计中（其中有效完整数据自由度由初级分层和聚类的数量决定，而不仅仅是由唯一数据观测数决定）时，这种情况在实际中可能发生。为了确保MI自由度被正确界定并更好地近似Student t参考分布的真实自由度，SAS采用了Barnard和Rubin (1999)的“小样本”方法来确定构建置信区间的自由度：

```
v^*_{mi} = \left[ \frac{1}{v_{mi}} + \frac{1}{\tilde{v}_{obs}} \right]^{-1}

where :
\tilde{v}_{obs} = (1 - \gamma)v_0 (v_0 + 1) / (v_0 + 3);
v_0 = complete data degrees of freedom;
\gamma = (1 + M^{-1})B / T.
```

PROC MI用于完整病例自由度参数的默认值为v0=infinite。在该默认值下，很明显Barnard-Rubin小样本自由度近似简化为原始MI自由度v_{mi}。然而，MI过程的EDF选项允许分析师覆盖默认值并为完整数据自由度指定一个有限的已知值。例如，在分层、聚类复杂样本设计下收集的数据的完整病例自由度通常近似为v0=(# PSUs – # Strata)。在后续章节中，基于NHANES、HRS或NCS-R调查数据集的示例将在PROC MIANALYZE命令行上使用EDF选项，将完整病例自由度设置为其复杂样本设计的适当近似值（例如，NHANES 2009–2010的EDF=16）。

因此，描述性总体统计量或模型中单个参数的MI置信区间是从多重插补估计值、其标准误以及具有v^*_{mi}自由度的Student t分布（Rubin and Schenker 1986）的临界值构建的：

```
CI_{(1-\alpha)}(\theta) = \overline{\theta} \pm t_{v^*_{mi}, 1-\alpha/2} \cdot \sqrt{T}
```



其中:

\(\hat{\nu}^*_{mi} = \text{the Barnard-Rubin estimate of the MI degrees of freedom.}\)

MI 置信区间通常用于报告由 PROC MI 或 PROC MIANALYZE 计算的单个总体统计量或模型参数。模拟研究表明，对于大样本量，此 MI 置信区间提供的总体值真实覆盖率非常接近标称 (1-a)% 覆盖率水平。

## 2.6 用于多元推断的 MI 过程

### 2.6.1 多参数假设检验

在回归和其他多元统计过程中，通常检验形式为 H0: \(\beta=\{\beta1,...,\beta q\}=\{0, ...,0\}\) 的多参数假设。用于进行此形式多元推断的 MI 过程（即 PROC MIANALYZE 中的 MULT 选项）是构建单个参数置信区间或 t 检验统计量的过程的直接扩展。参数向量的 MI 估计是通过对多参数向量的 m=1,...,M 次重复估计求平均计算得出的:

\(\bar{\theta} = \frac{1}{M} \sum_{m=1}^{M} \hat{\theta}_m\)

\(\bar{W}\) 是 q×1 参数向量的 q×q 类内协方差矩阵，通过对 m=1,...,M 次重复的协方差矩阵求平均计算得出:

\(\bar{W} = \frac{1}{M} \sum_{m=1}^{M} \hat{W}_m\)

类间协方差矩阵定义为:

\(B = \left( \frac{1}{M-1} \right) \sum_{m=1}^{M} (\hat{\theta}_m - \bar{\theta})(\hat{\theta}_m - \bar{\theta})'\)

T，即总协方差矩阵，定义为:

$$T = \overline{W} + \left(I + \frac{1}{M}\right) B$$

遗憾的是，在许多实际应用中，当 \(\theta\) 中多元参数的数量 (q) 相对于 MI 重复次数 (M) 较大时，类间协方差矩阵 B 的估计不稳定。出于此原因，PROC MI ANALYZE 使用 T 的更稳定估计:

$$\tilde{T} = (1+r)\overline{W}$$ 其中: $$r = (1 + 1/M) \times trace(B\overline{W}^{-1}) / q$$ = \(\theta\) 中 \(j = 1,...,q\) 个参数因缺失数据导致的方差相对增加的平均值。

为检验多元原假设，\(H0: \overline{\theta} = \theta_0\)，使用一种特殊的 Wald 检验 F 统计量:

$$F = (\overline{\theta} - \theta_0)' \tilde{T}^{-1} (\overline{\theta} - \theta_0) / q$$

在原假设下，该检验统计量服从具有 q 和

$$v_j = \frac{1}{2}(p+1)(M-1)(1 + \frac{1}{r_j})^2$$

自由度，其中:

$$r = (1 + \frac{1}{M}) \times trace(B\overline{W}^{-1}) / q$$

对于 M 较大的情况（即 q(M-1) > 4），PROC MI ANALYZE 使用 Li、Raghunathan 和 Rubin (1991) 提出的分母自由度的替代表达式:

$$v_2 = r + (t-4) \left[ 1 + \frac{1}{r} \times \left( 1 - \frac{2}{t} \right) \right]^2$$

### 2.6.2 线性假设检验

在各种形式的“回归分析”中，关于参数的线性假设检验可以用矩阵表示法表示为: \(H_0 : L\beta = c\)

其中 β 是回归参数向量，L 是定义检验的系数矩阵，c 是常数向量。在许多情况下，感兴趣的假设设置 c=0。要在 PROC MI ANALYZE 中检验此类线性假设，标准 TEST 语句与 MULT 选项一起使用，以生成 Wald F 检验统计量来检验线性假设。

## 2.7 需要多少次多重插补重复？

理论上，当重复次数为无穷大（M=∞）时，多重插补方法的统计效率最大化。幸运的是，同样的理论告诉我们，如果我们选择只使用适度的有限次重复（例如，M=5、10 或 20），与理论最大值相比的效率损失相对较小。MI 分析的 SAS 输出中报告的相对效率度量为:

```
RE = (1 + λ/M)^-1
```

- 其中:
- λ 是缺失信息的比例;
- 以及 M 是 MI 重复次数

如果缺失数据率及因此缺失信息比例适中（< 20%），基于 M=5 或 M=10 次重复的 MI 分析将达到最大统计效率的 > 96%。如果缺失信息比例较高（30% 至 50%），建议分析师指定 M=20 或 M=30，以保持最小相对效率为 95% 或更高。历史上，大多数实际 MI 应用的经验法则是使用 M=5，这也是 PROC MI 中的当前默认值。最近的研究表明，使用更多重复次数可以带来好处，以实现 MI 置信区间更好的标称覆盖率或 MI 假设检验的标称功效水平。Van Buuren (2012) 建议采用一种实际的“阶梯式”方法，即所有初始 MI 分析均使用 M=5 次重复进行。当分析达到确定最终模型的阶段时，可以使用 M=30 或 M=50 次重复重新进行插补，以确保最终结果不会遭受相对效率损失。在提供此建议时，作者还指出，最后这一确认步骤不太可能改变基于 M=5 次重复分析所得出的任何结论。

## 2.8 总结

本章为多重插补过程提供了理论基础。有了这个基础，后续章节将介绍 PROC MI 和 PROC MIANALYZE 语法的详细信息，以及 SAS 中 MI 过程的实际应用。

# 第 3 章：多重插补准备

- 3.1 规划插补会话
- 3.2 选择要包含在多重插补中的变量
- 3.3 缺失数据的量和模式
- 3.4 要插补的变量类型
- 3.5 插补方法
- 3.6 插补次数（MI 重复次数）
- 3.7 多重插补过程概述
- 3.8 多重插补示例
- 3.9 总结

## 3.1 规划插补会话

第 3 章提供了规划和执行多重插补会话的示例。前几章介绍的多重插补方法以逐步方式进行考虑，随后是整个过程运行的简单介绍性示例。本章中的示例故意设计得简单，以便为规划和执行更复杂的多重插补项目提供基础。

## 3.2 选择要包含在多重插补中的变量

从第 2.2.1 节可知，多重插补分析的第一步是确定将在 PROC MI 步骤中使用的“插补模型”。严格来说，这要求我们做两件事：1) 确定希望在插补运行中包含的变量集；以及 2) 对所选变量的联合分布做出尽可能好的选择或假设。在这里，我们将专注于选择要在插补运行中包含的变量。对所选变量显式或隐式选择分布假设（例如，多元正态分布）的要求将取决于我们选择插补的变量类型和缺失数据的模式。由于使用真实数据和示例来开发插补模型识别的这一方面要简单得多，因此我们将此话题的详细讨论推迟到后续章节。

选择用于缺失数据插补的变量可能是一项复杂的任务。如果你是多重插补分析的新手，这可能更像是“艺术”而非“科学”。不要让这让你感到畏惧。诚然，随着经验的增加，你可能会获得更多洞察力和精巧性，但如果你遵循几条基本规则，本书中描述的 SAS 过程将使你能够进行统计稳健的多重插补和分析。为了帮助你入门，这里再次列出三条简单规则（van Buuren 2012）:

- 1. 包含所有关键分析变量，无论它们是否有缺失数据;
- 2. 包含其他与你打算分析的变量相关或关联的变量（无论这些变量是否最终会被包含在你的分析中）;
- 3. 包含预测分析变量上项目缺失数据的变量（同样，无论这些变量是否最终会进入你的分析）。

另外，请记住第 2 章中的建议：“当有疑问时，在插补模型中包含更多变量更好。”





在实践中，与待插补变量建立相关性/关联性，只需对变量之间进行相关性/回归分析或关联性检验即可。评估“与缺失性相关”可以通过对变量的缺失性二元指标（1=观察到，0=缺失）在候选协变量集上进行回归（例如 logit/probit），并选择那些是缺失结果的重要预测因子的变量来完成。有关明智选择插补模型变量的讨论，请参阅第 2 章，第 2.1 节，或参阅 Shafer (1997) 或 Allison (2001) 以获取更多详细信息。

作为介绍性示例，请考虑数据集 teen_behavior，其中包含若干与青少年行为相关的变量。我们首先使用 PROC CONTENTS 来检查数据集中的变量和观测值数量。

```
proc contents data=teen_behavior;
run;
```

## 输出 3.1：Teen_Behavior 数据集 CONTENTS 列表的部分输出

| # | 变量 | 类型 | 长度 | 格式 | 输入格式 | 标签 |
|---|---|---|---|---|---|---|
| 6 | FamilyIncomePastYear | Num | 8 | BEST8. | F8. | 过去一年家庭收入 |
| 1 | ID | Num | 8 | BEST8. | F8. | ID |
| 4 | NumberDrinksPast30Days | Num | 8 | BEST8. | F8. | 过去 30 天饮酒次数 |
| 5 | NumberDrugsPast30Days | Num | 8 | BEST8. | F8. | 过去 30 天用药次数 |
| 2 | PreTeenIntercourse | Num | 8 | BEST8. | F8. | 青春期前性行为 |
| 3 | STDPast12Months | Num | 8 | BEST8. | F8. | 过去 12 个月性传播疾病 |
| 7 | age | Num | 8 | BEST8. | F8. | 年龄 |

输出 3.1 显示所有变量的类型均为 Type= Num（数值型），n=15。为简单起见且便于检查，本章使用小型数据集，但在后续章节中将转向大型数据集。各变量的描述如下：

过去一年家庭收入 (FAMILYINCOMEPASTYEAR): 表示过去一年家庭收入的连续数值型变量
案例标识符 (ID): 用作案例标识符的连续数值型变量
过去 30 天饮酒次数 (NUMBERDRINKSPAST30DAYS): 表示过去 30 天饮酒次数的连续数值型变量
过去 30 天用药次数 (NUMBERDRUGSPAST30DAYS): 表示过去 30 天用药次数的计数
13 岁前性行为 (PRETEENINTERCOURSE): 数值型二元变量，指示受访者是否在 13 岁前发生过性行为
过去 12 个月性传播疾病 (STDPAST12MONTHS): 数值型二元指标，指示受访者是否在过去 12 个月内患有性传播疾病
受访时年龄 (AGE): 表示受访时年龄的连续数值型变量

作为本书后续章节的前奏，我们介绍了一种检查缺失数据模式和组均值的关键方法：使用 NIMPUTE=0 和 SIMPLE 选项的 PROC MI。这种探索缺失数据模式和比率的方法被广泛使用，因为它提供了缺失数据模式、每个变量和组的缺失数据量以及组均值的简洁网格显示，以及指定变量的单变量和相关统计量。本示例将 CLASS 语句与 FCS 语句结合使用，以说明如何纳入分类变量，例如 13 岁前发生性行为的指标和过去 12 个月内患有性传播疾病的指标。

```
proc mi data=teen_behavior nimpute=0 simple;
class preteenintercourse stdpast12months;
fcs;
var Id FamilyIncomePastYear NumberDrinksPast30Days NumberDrugsPast30Days PreTeenIntercourse STDPast12Months age;
run;
```

## 输出 3.2：青少年行为数据集的缺失数据模式

| 组 | FamilyIncomePastYear | NumberDrinksPast30Days | NumberDrugsPast30Days | PreTeenIntercourse | STDPast12Months | age | 频数 | 百分比 | 组 ID | FamilyIncomePastYear | NumberDrinksPast30Days | NumberDrugsPast30Days | PreTeenIntercourse | STDPast12Months | age | 频数 | 百分比 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | x | x | x | x | x | x | 10 | 30.37 | 7.000000 | 0.0446 | 0.1748088 | 2.000000 | 1.000000 | | | |
| 2 | x | x | x | x | x | x | 20 | 26.67 | 8.000000 | 0.4603 | 0.1446667 | 2.000000 | 10.000000 | | | |
| 3 | x | x | x | x | x | x | 2 | 12.12 | 10.000000 | 0.4403 | 0.1100000 | 5.000000 | 10.000000 | | | |

输出 3.2 显示了一种任意缺失数据模式，其中 PRETEENINTERCOURSE 和 FAMILYINCOMEPASTYEAR 均存在一些缺失数据。

## 输出 3.3：青少年行为数据集的描述性统计

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 | 缺失值计数 | 缺失值百分比 |
|---|---|---|---|---|---|---|---|
| ID | 15 | 8.00000 | 4.47214 | 1.00000 | 15.00000 | 0 | 0.00 |
| FamilyIncomePastYear | 13 | 95683 | 27257 | 23400 | 99000 | 2 | 13.33 |
| NumberDrinksPast30Days | 15 | 11.13333 | 8.79015 | .0 | 30.00000 | 0 | 0.00 |
| NumberDrugsPast30Days | 15 | 4.66667 | 4.02995 | .0 | 13.00000 | 0 | 0.00 |
| age | 15 | 15.73333 | 1.57963 | 13.00000 | 18.00000 | 0 | 0.00 |

| | ID | FamilyIncomePastYear | NumberDrinksPast30Days | NumberDrugsPast30Days | age |
|---|---|---|---|---|---|
| ID | 1.000000000 | 0.294723434 | 0.221677037 | 0.206107012 | 0.101111597 |
| FamilyIncomePastYear | 0.294723434 | 1.000000000 | -0.378103192 | 0.174529629 | -0.673985185 |
| NumberDrinksPast30Days | 0.221677037 | -0.378103192 | 1.000000000 | -0.157962843 | 0.739367633 |
| NumberDrugsPast30Days | 0.206107012 | 0.174529629 | -0.157962843 | 1.000000000 | -0.048826221 |
| age | 0.101111597 | -0.673985185 | 0.739367633 | -0.048826221 | 1.000000000 |

在输出 3.3 中，我们看到了在 PROC MI 语句中指定 SIMPLE 选项的结果。请注意，变量 PRETEENINTERCOURSE 和 STDPast12MONTHS 均编码为取值为 0 或 1 的二元指标，在此探索性分析中不被视为连续变量。输出包括标准单变量统计量，以及示例数据集中连续变量的缺失值计数和百分比。该选项还会生成连续变量的成对相关系数估计。

对于插补步骤，二元指标变量将在 CLASS 语句中声明为分类变量，如上所示。我们的数据探索表明，两个变量 PRETEENINTERCOURSE 和 FAMILYINCOMEPASTYEAR 有需要插补的缺失值。其余完全观察到的变量（案例 ID 除外）将包含在多变量插补模型中。

## 3.3 缺失数据的量和模式

评估缺失数据的量和模式是我们多重插补中的一个重要步骤。我们在第 3.2 节中简要介绍了此步骤，但在此将更详细地阐述。这一探索性步骤将有助于确定缺失数据问题是否可以使用 PROC MI 选项来插补单调缺失数据（参见第 2.3.2 节），或者是否需要采用适用于插补任意缺失数据模式的 MCMC 或 FCS 方法之一（参见第 2.3.3 节）。回顾第 2 章，在缺失数据模式为任意但除少数变量外所有变量的缺失数据量均较小的情况下，SAS 可以使用 MCMC 方法和 MONOTONE 选项将问题转换为单调模式，然后应用 MONOTONE 过程来完成其余变量的插补。

目前，让我们不必担心将使用的确切多重插补方法。我们将在后续章节和示例中详细介绍这一点。让我们在此专注于如何分析关键变量中缺失性的基本比率和模式。在实践中，这些缺失数据特征可以通过研究 PROC PRINT 的打印输出（假设数据集较小）、PROC FREQ 的频数表（最适合分类变量）、使用 PROC MEANS/PROC UNIVARIATE 进行分布分析（最适合连续数值型变量），或使用带有 NIMPUTE=0 选项的 PROC MI 来描述和/或可视化。

如前所述，后一种方法，即使用 PROC MI 和


NIMPUTE=0 与所选选项一起使用，是大多数情况下的不错选择，因为它为数据集中所有数值变量提供了简洁的缺失数据模式网格。该网格以易于评估模式的方式显示缺失数据模式，即单调、近乎单调或完全任意。它还提供汇总统计信息，例如变量均值以及按观测值和缺失值模式定义的每个唯一案例分组（网格行）中分配的案例的频数。使用我们刚刚介绍的 SIMPLE 选项，还可以获取每个变量的总体单变量统计信息，例如均值、标准差、最小值和最大值。

例如，请考虑使用以下代码在数据步骤中创建的数据集 sample。变量 ID 仅用作案例标识符，HEARTBEAT 表示每分钟心跳次数，AGE 包含以年为单位的年龄。

```
data sample;
   input id heartbeat age;
   datalines;
1   32   66
2   99   68
3   47   62
4   43   93
5   24   100
6   86   58
7   40   .
8   67   38
9   26   .
10  45   20
11  47   58
12  83   93
13  41   .
14  55   57
15  51   97
16  77   80
17  80   82
18  63   38
19  59   26
20  57   57
;
run;
```

让我们同时使用 PROC PRINT 和 PROC MI（带有 NIMPUTE=0 选项）来检查缺失数据的量和模式。

```
proc print data=sample noobs;
run;
```

### Output 3.4：PROC PRINT 的列表输出

| id | heartbeat | age |
|---|---|---|
| 1 | 32 | 66 |
| 2 | 99 | 68 |
| 3 | 47 | 62 |
| 4 | 43 | 93 |
| 5 | 24 | 100 |
| 6 | 86 | 58 |
| 7 | 40 | . |
| 8 | 67 | 38 |
| 9 | 26 | . |
| 10 | 45 | 20 |
| 11 | 47 | 58 |
| 12 | 83 | 93 |
| 13 | 41 | . |
| 14 | 55 | 57 |
| 15 | 51 | 97 |
| 16 | 77 | 80 |
| 17 | 80 | 82 |
| 18 | 63 | 38 |
| 19 | 59 | 26 |
| 20 | 57 | 57 |

输出 3.4 显示，ID 和 HEARTBEAT 两个变量的数据均完整观测，而 AGE 在 20 条记录中有 3 条存在缺失数据。鉴于数据集规模较小，可以轻松直观地检查缺失数据模式，并确定这是一种单调缺失数据模式，AGE 上有 15% 的缺失数据。或者，我们可以使用带有 NIMPUTE=0 选项的 PROC MI 来方便地获取缺失数据量和模式的信息（此时不实际插补任何数据）。

请注意，任何分类变量都将被视为连续变量，因为默认情况下 PROC MI 假设在最终创建实际插补时将使用 MCMC 方法。（在本示例中，所有变量均为连续变量。）

```
proc mi data=sample nimpute=0;
run;
```

### Output 3.5：带有 NIMPUTE=0 选项的 PROC MI 结果

| Model Information |
|---|
| Data Set | WORK.SAMPLE |
| Method | MCMC |
| Multiple Imputation Chain | Single Chain |
| Initial Estimates for MCMC | EM Posterior Mode |
| Start | Starting Value |
| Prior | Jeffreys |
| Number of Imputations | 0 |
| Number of Burn-in Iterations | 200 |
| Number of Iterations | 100 |
| Seed for random number generator | 215561001 |

| Group | ID | heartbeat | age | Freq | Percent | Group Means ID | Group Means heartbeat | Group Means age |
|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | 17 | 85.00 | 10.647059 | 59.705882 | 64.294118 |
| 2 | X | X | . | 3 | 15.00 | 9.666667 | 35.666667 | . |

输出 3.5 再次强调，ID 和 HEARTBEAT 数据完整，而 AGE 在该数据集的 20 条记录中有 3 条存在缺失数据。“模型信息”输出标题中的附加信息仅列出了各种 PROC MI 设置的基本信息，包括将“插补次数”设置为零（NIMPUTE=0）。此处列出的其他设置将在后续章节中更详细地讨论。

“缺失数据模式”网格显示了两组数据模式：Group=1，由三个变量均完全观测（用 X 表示）的数据组成；Group=2，表示 ID 和 HEARTBEAT 数据完整，但 AGE 缺失（用 ‘.’ 表示）。表格的其余部分提供了数据模式的案例频数和百分比以及每个变量的模式特定均值等汇总统计信息。请注意，观测到的 Group 1 中 HEARTBEAT 的均值为 59.71 次/分钟，而 Group 2 的均值要低得多，为 35.67。这种缺失数据模式被视为单变量单调模式。

## 3.4 待插补变量的类型

一旦确定了要纳入插补模型的变量以及缺失数据的量和模式，就需要处理待插补变量的类型和特征。在此上下文中，变量类型是指数值型或字符型。变量类型可以从 PROC CONTENTS 输出中确定。此外，每个需要插补的变量都可以表征为连续型（数值型）或分类型（数值型或字符型）。注意：MI 过程允许使用字符型或数值型分类变量，但连续变量必须是数值型。变量特征/类型的确定会影响插补中使用的插补方法和模型的选择。

为示例，请考虑数据集 **income**。我们使用 PROC PRINT 生成此简单数据集的列表。

```
proc print noobs data=income;
run;
```

### Output 3.6：Income 数据集的列表打印

| ID | AGE | GENDER | INCOME |
|---|---|---|---|
| 1 | 32 | F | 10000 |
| 2 | 56 | M | 20000 |
| 3 | 73 | | 38765 |
| 4 | 26 | F | 32466 |
| 5 | 76 | M | 76897 |
| 6 | 40 | M | 32454 |
| 7 | 41 | | 56463 |
| 8 | 32 | F | 101345 |
| 9 | 65 | F | 10356 |
| 10 | 56 | F | 76547 |

在输出 3.6 中，我们可以看到 **income** 数据集包含四个变量：ID=案例标识符，AGE=年龄，GENDER=受访者性别，INCOME=受访者年收入。除 GENDER 外，均为数值变量。ID 用作唯一案例标识符，AGE 和 INCOME 均完全观测且为连续型，而 GENDER 是一个二元字符变量，10 条记录中有 2 条存在缺失数据（由默认空格表示）。对于记录和变量数量有限的小型数据集，打印输出方法已足够，但对于较大的数据集，则需要更通用的一组工具。

使用 PROC CONTENTS 确定 SAS 变量类型，然后对数值变量使用 PROC MEANS 进行分布分析，对分类变量使用 PROC FREQ 进行分布分析，这通常足以满足一般数据探索的需求。让我们将这些技术应用于 **income** 数据集。

```
proc contents data=income;
run;
```

### Output 3.7：PROC CONTENTS 的部分输出

| # | Variable | Type | Len | Format | Informat | Label |
|---|---|---|---|---|---|---|
| 2 | AGE | Num | 8 | BEST8. | F8. | Age |
| 3 | GENDER | Char | 8 | $8. | $8. | Gender |
| 1 | ID | Num | 8 | BEST8. | F8. | ID |
| 4 | INCOME | Num | 8 | BEST8. | F8. | Income |

输出 3.7 说明了 PROC CONTENTS 的部分输出，包括数据集中每个变量的位置、名称、类型、长度、格式和输入格式。在 **income** 数据集中，AGE、ID 和 INCOME 的类型为数值型，GENDER 的类型为字符型。

为了检查变量分布，介绍了 PROC MEANS（用于连续变量）和 PROC FREQ（用于分类变量）。请注意，我们包含了 NMISS 选项（PROC MEANS）和 MISSING 选项（PROC FREQ TABLES 语句），以显示每个变量的缺失观测值计数。

```
proc means data=income n nmiss mean min max;
run;
```

### Output 3.8：Income 数据集中连续变量的均值分析

| Variable | N | N Miss | Mean | Minimum | Maximum |
|---|---|---|---|---|---|
| AGE | 10 | 0 | 50.5000000 | 25.0000000 | 76.0000000 |
| INCOME | 10 | 0 | 46527.30 | 10000.00 | 101345.00 |
| ID | 10 | 0 | 6.5000000 | 1.0000000 | 10.0000000 |

输出 3.8 提供了每个连续变量的详细信息，包括缺失值数量（N Miss）以及非缺失值的均值、最小值和最大值。在此，我们注意到 ID、AGE 或 INCOME 均无缺失数据。

```
proc freq data=income;
tables gender / missing;
run;
```




## 输出 3.9：收入数据集中分类变量的频数表分析

| 性别 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| | 2 | 20.00 | 2 | 20.00 |
| F | 5 | 50.00 | 7 | 70.00 |
| M | 3 | 30.00 | 10 | 100.00 |

在输出 3.9 中，GENDER 的频数表包括以空格表示的缺失数据（SAS 对字符变量的默认值），“F” 表示女性，“M” 表示男性。GENDER 上有缺失数据的两个记录占总样本的 20%。输出 3.6-3.9 提供了关键信息，例如变量类型/特征、数据值、缺失和观测数据的数量，以及可用于插补的变量的特征。

在 PROC MI 中使用 CLASS、VAR 和 FCS 语句，并指定 nimpute=0，将提供该数据集中所有变量的缺失数据信息/模式，包括字符分类变量 GENDER。

```
proc mi data=income nimpute=0;
class gender;
fcs;
var id age income gender;
run;
```

## 输出 3.10 收入数据集中的缺失数据模式

| 组 | ID | 年龄 | 收入 | 性别 | 频数 | 百分比 | 组均值 ID | 组均值 年龄 | 组均值 收入 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | X | 8 | 80.00 | 5.625000 | 48.875000 | 45007 |
| 2 | X | X | X | . | 2 | 20.00 | 5.000000 | 57.000000 | 47809 |

输出 3.10 包含 FCS 模型规范信息，但由于未执行插补，这些细节虽被记录但置于背景中。若执行了插补，FCS 方法将使用判别函数方法来插补分类变量 GENDER 的缺失值。

## 3.5 插补方法

迄今为止，我们已考虑了插补模型中使用的变量、缺失数据的数量和模式，以及要插补的变量类型。一个重要且相关的问题是应使用哪种插补方法。由于 SAS v9.4 中可用的插补方法已在第 2 章中详细讨论，我们在此不再重复此信息。后续章节中介绍的每个应用将提供关于为您的插补模型选择最合适方法的实用指导。

## 3.6 插补次数（MI 重复次数）

所需的 MI 重复次数是一个常见问题。早期研究表明，相对于独立 MI 重复次数为无穷大（M=∞）的理论最优情况，只需 M=5 或 M=10 次重复即可实现高水平的相对效率（RE）。然而，SAS 报告的 RE 统计量衡量的是多重插补重复“恢复”的信息比例（相对于最优情况）。它是插补方差的组间（B）和组内（W）成分大小的函数。简要提醒一下，在多重插补中，完美效率 1.0 只能通过无限次插补重复来实现，这在实践中显然是不可能的。一般来说，只需 5 到 10 次插补即可达到可接受的相对效率（Rubin 1987）。RE 公式如下：

```
RE = (1 + \frac{\lambda}{M})^{-1}
```

其中 λ 是缺失信息率，M 是插补次数。

例如，重新考虑之前数据步骤中创建的示例数据的缺失数据模式网格。

```
proc mi data=sample nimpute=0;
run;
```

## 输出 3.11：示例数据集的缺失数据模式

| 组 | id | 心跳 | 年龄 | 频数 | 百分比 | id（组均值） | 心跳（组均值） | 年龄（组均值） |
|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | 17 | 85.00 | 10.647059 | 59.705882 | 64.294118 |
| 2 | X | X | . | 3 | 15.00 | 9.666667 | 35.666667 | . |

我们观察到 AGE 有 15% 的缺失数据（20 条记录中的 3 条）。根据 PROC MI 文档中的表 61.7，当 M=5 时，将实现约 0.97 的相对效率，而增加插补次数只会带来相对效率的适度增益。（有关常见 M 和缺失信息率的概述，请参阅 PROC MI 文档中的表 61.7。）请记住，缺失信息率通常不等于缺失数据率，因为缺失信息是 AGE 插补的组内和组间插补方差的函数。

最近，关于 MI 重复次数 M 与参数估计的 95% MI 置信区间所实现的“覆盖率”之间关系的研究，导致建议使用更多的 MI 重复次数，以确保对目标参数的推断保持无偏。例如，Allison (http://www.statisticalhorizons.com/more-imputations) 和 Bodner (2008) 表明，更高的插补次数通常会产生更稳定、更准确的 SE、CI 和 p 值。鉴于在 SAS MI 分析中请求更多重复次数（例如，M=3 与 M=20）的唯一代价是增加计算处理，因此生成更多插补重复以换取更高精度是一种潜在有益的方法。在本卷中，大多数示例基于最少 M=5 次 MI 重复。作为每项数据分析的最佳实践，我们建议在数据分析的探索阶段使用较少的 MI 重复次数（M=5 或 M=10），然后在较高的重复次数下（例如，M=30 到 M=100）重复最终分析。这种“敏感性分析”将识别分析人员关键推断统计量（例如，CI 半宽、假设检验的 p 值）是否以任何统计学上有意义的方式发生变化。如果在较高重复次数下重复分析时发生显著变化，则应报告基于更计算密集型方法的最终结果。

## 3.7 多重插补过程概述

PROC MI 旨在使用几种可选多重插补方法之一填充缺失数据。这是三步多重插补过程中的第 1 步。MI 语句是必需的，它要么使用所有默认设置执行过程，要么使用用户指定的选项来覆盖默认设置。如已演示，该语句可用于通过带有可选 nimpute=0 规范（不执行插补）的 PROC MI 来检查缺失数据模式。在初步检查缺失数据模式并考虑影响插补过程的几个问题后，PROC MI 用于插补并创建 M 个插补数据集。

多重插补过程的第二步是使用标准 SAS 过程或 SAS SURVEY 过程分析完整（插补后）的数据集。默认情况下，PROC MI 报告插补模型中每个连续变量的无权重均值的多重插补估计和推断统计量。然而，许多其他单变量和多变量统计量的 MI 估计需要额外步骤：由 PROC MI 生成的多重插补数据由 SAS 过程分析，然后使用 PROC MIANALYZE 合并以进行 MI 估计和推断。标准过程及其相应的 SURVEY 过程的典型示例包括：用于均值分析的 PROC MEANS（由于 PROC MI 默认提供均值分析，可配合 BY/DOMAIN 组或类似技术）/PROC SURVEYMEANS；用于频数表分析的 PROC FREQ/PROC SURVEYFREQ；用于线性回归模型的 PROC REG/PROC SURVEYREG/PROC GLM/PROC GENMOD 等；用于 Cox 比例风险回归模型生存分析的 PROC PHREG/PROC SURVEYPHREG；以及用于具有多种因变量类型（二元、多类、有序）和链接函数（例如，logit、probit、互补 log-log 选项）的逻辑回归的 PROC LOGISTIC/PROC SURVEYLOGISTIC。

在第 2 步中，SAS 过程用于输出每个 MI 重复估计的统计量数据集，并组织为输入到 PROC MIANALYZE。例如，我们使用 BY _IMPUTATION_ 语句对输入数据集中的每个多重插补重复重复分析。m=1 到 M 次重复分析的输出格式取决于第 2 步中使用的过程以及 PROC MIANALYZE 预期的分析。

在第三步也是最后一步中，PROC MIANALYZE 合并第 2 步的结果，以生成多重插补估计及其估计方差，从而允许用户从 MI 数据集进行统计推断。PROC MIANALYZE 被视为 PROC MI 的配套过程，因为它完成了三步过程。

这些过程及各种选项将通过后续章节中介绍的许多示例应用进行演示。

## 3.8 多重插补示例

本节介绍了一个多重插补的入门示例，使用数据集 **housesprice3**，该数据集包含连续变量和分类变量，并表现出任意的缺失数据模式。在本示例中，我们演示了完整的三步多重插补过程。

我们的分析目标是对房屋价格（PRICE）进行线性回归，自变量为房屋面积（SQFEET）和卧室数量（BEDRM）。

我们首先使用 PROC CONTENTS 和不执行插补的 PROC MI 来确定将纳入插补模型的变量类型以及缺失数据的数量和模式。然后我们进行多重插补以填补缺失数据值，接着是对 MI 重复数据集进行回归分析，并使用 PROC MIANALYZE 生成回归的 MI 估计及相应的推断统计量。




模型。

```
proc contents data=houseprice3;
run;
```

### 输出 3.12：Houseprice3 数据集内容列表的部分输出

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 2 | bedrm | 数值 | 8 | 卧室数量 |
| 3 | price | 数值 | 8 | 房屋价格 |
| 1 | sqfeet | 数值 | 8 | 房屋面积 |

输出 3.12 由 PROC CONTENTS 的选定输出组成，并指示所有变量的类型均为数值型，长度为 8。

接下来，我们使用不进行插补的 PROC MI（NIMPUTE=0）来检查缺失数据模式。

```
proc mi data=houseprice3 simple nimp=0;
run;
```

### 输出 3.13：不进行插补的 PROC MI——缺失数据模式和简单统计量

| 组 | sqfeet | bedrm | price | 频数 | 百分比 | sqfeet | bedrm | price |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | X | X | X | 17 | 60.71 | 1532.647059 | 2.882353 | 85974 |
| 2 | X | X | . | 7 | 25.00 | 1229.285714 | 3.142857 | . |
| 3 | . | X | X | 4 | 14.29 | . | 3.250000 | 83980 |

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 | 缺失值计数 | 缺失值百分比 |
|---|---|---|---|---|---|---|---|
| sqfeet | 24 | 1444 | 336.71581 | 720.00000 | 2105 | 4 | 14.29 |
| bedrm | 28 | 3.00000 | 0.60858 | 2.00000 | 4.00000 | 0 | 0.00 |
| price | 21 | 85594 | 22229 | 30000 | 125000 | 7 | 25.00 |

输出 3.13 显示，三个变量的缺失数据模式是任意的，待插补的两个变量（PRICE 和 SQFEET）是连续变量，第三个变量卧室数量（BEDRM）是完全观察到的。在执行实际插补之前，检查每个变量的边缘分布以确定样本值是否高度偏斜，或者是否存在可能影响 PROC MI 对缺失值预测分布估计的极端异常值是有用的。

在此，我们使用 PROC SGPLOT 为两个连续变量 PRICE 和 SQFEET 各生成带有叠加正态曲线的直方图和箱线图。

```
proc sgplot data=houseprice3;
histogram sqfeet; density sqfeet;
run;

proc sgplot data=houseprice3;
histogram price; density price;
run;
```

### 图 3.1：房屋面积直方图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_89_0.png)

### 图 3.2：房屋价格直方图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_89_1.png)

图 3.1 和 3.2 呈现带有叠加正态曲线的直方图。它们为插补中使用的两个连续变量 SQFEET 和 PRICE 的正态性假设提供了非正式检查。尽管此示例数据集的样本量较小，限制了以图形方式分析数据分布特性的能力，但每个变量看起来都呈相对对称分布，即使不符合正态分布也是如此。

对于房屋中的卧室数量 BEDRM，我们再次使用 PROC SGPLOT 生成横向条形图。

```
proc sgplot data=houseprice3;
hbar bedrm;
run;
```

### 图 3.3：家中卧室数量的横向条形图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_90_0.png)

VBOX 语句生成 SQFEET 和 PRICE 的垂直箱线图。

```
proc sgplot data=houseprice3;
vbox sqfeet;
run;

proc sgplot data=houseprice3;
vbox price;
run;
```

### 图 3.4：房屋面积箱线图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_90_1.png)

### 图 3.5：要价箱线图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_91_0.png)

图 3.4 和 3.5 呈现箱线图，用于对插补中使用的两个连续变量 SQFEET 和 PRICE 的分布进行视觉检查。在这些图中，我们寻找极端异常值以及每个变量的整体分布。图 3.1–3.2 和图 3.4–3.5 均未提供强有力证据表明插补模型中需要进行变量转换。由于卧室数量是分类变量，因此未将其包含在此次评估中。

由于数据探索步骤显示，待插补的变量均为连续变量，且带有一个完全观察到的分类协变量，并且数据集具有任意缺失数据模式，因此 FCS 插补方法是一种合适的选择。对于此简单示例，我们主要使用默认选项，但指定了一个 SEED 值。种子用于启动插补过程中使用的随机数生成。指定固定 SEED 值使分析师能够精确复制随机数生成序列，并重现多重插补分析运行的结果。对于其他设置，使用默认值：FCS 方法的 M=5 次重复和 20 次烧入迭代。

插补使用以下代码执行。

```
proc mi data=houseprice3 out=out_imputed seed=678;
fcs regression (price sqfeet);
var sqfeet bedrm price;
run;
```

VAR 语句列出用于插补的变量，OUT= 选项指定创建输出数据集 out_imputed，其中各数据记录由名为 _IMPUTATION_ 的自动 SAS 变量标识，其值为 1–5，对应于插补过程的五次重复。

### 输出 3.14：PROC MI 示例输出

| 数据集 | WORK.HOUSEPRICE3 |
| 方法 | FCS |
| 插补次数 | 5 |
| 烧入迭代次数 | 20 |
| 随机数生成器种子 | 678 |

| 方法 | 插补变量 |
| 回归 | sqfeet bedrm price |

| 组 | sqfeet | bedrm | price | 频数 | 百分比 | 组均值 sqfeet | bedrm | price |
| 1 | X | X | X | 17 | 60.71 | 1532.647058 | 2.882353 | 85974 |
| 2 | X | X | . | 7 | 25.00 | 1229.285714 | 3.142857 | . |
| 3 | . | X | X | 4 | 14.29 | . | 3.250000 | 83980 |

| 变量 | 组间 | 组内 | 总计 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
| sqfeet | 345.999487 | 4007.593378 | 4422.792762 | 21.741 | 0.103603 | 0.097844 | 0.980807 |
| price | 4614725 | 19145998 | 24569398 | 15.856 | 0.282971 | 0.238850 | 0.954408 |

| 变量 | 均值 | 标准误 | 95% 置信限下限 | 95% 置信限上限 | DF | 最小值 | 最大值 | Mu0 | H0: 均值=Mu0 的 t 值 | Pr > |t| |
| sqfeet | 1442.402987 | 66.504081 | 1304.39 | 1580.42 | 21.741 | 1417.395986 | 1464.299350 | 0 | 21.69 | <.0001 |
| price | 84254 | 4956.144484 | 73739.96 | 94768.74 | 15.855 | 81177 | 86238 | 0 | 17.00 | <.0001 |

输出 3.14 显示了我们插补问题的 PROC MI 标准输出。此输出中包含的方差信息涉及已插补缺失值的 PRICE 和 SQFEET 变量的估计均值的多重插补方差。

参数估计输出也涉及 PRICE 和 SQFEET 均值的估计，并包括每个学生的合并 MI 标准误和 MI 95% 置信限。用于构建 SQFEET 均值 95% 置信区间的 Student t 分布临界值的 MI 自由度为 21.741。如第 2.5.3 节所述，PROC MI 使用 Barnard 和 Rubin (1999) 推导的特殊公式，来估计构建 SQFEET 和 PRICE 真实均值的 MI 置信区间的自由度。

接下来，我们按重复检查输出数据集中 PRICE 和 SQFEET 的均值，作为对插补结果的非正式检查。五个插补数据集包含在 **out_imputed** 数据集中，并由 _IMPUTATION_ 变量标识，其值为 1–5。鉴于 MI 过程的变异性，我们预期五个均值相似但不完全相同。

```
proc means data=out_imputed mean;
class _imputation_;
var price sqfeet;
run;
```

### 输出 3.15：按插补次数分析的价格均值

| 插补编号 | N Obs | 变量 | 均值 |
|---|---|---|---|
| 1 | 28 | price | 85050.25 |
| | | sqfeet | 1464.30 |
| 2 | 28 | price | 86238.16 |
| | | sqfeet | 1429.05 |
| 3 | 28 | price | 81176.79 |
| | | sqfeet | 1449.29 |
| 4 | 28 | price | 82993.62 |
| | | sqfeet | 1417.96 |
| 5 | 28 | price | 85812.93 |
| | | sqfeet | 1451.42 |

每个 M=5 个插补数据集对 SQFEET 和 PRICE 均值的估计略有不同，这是由于缺失数据的插补值不同所致（输出 3.15）。

尽管 PROC MI 默认已为 SQFEET 和 PRICE 变量的均值提供了 MI 估计和置信区间，但本练习中我们假设的分析目标是估计房屋价格（PRICE）对房屋面积和卧室数量的回归。因此，我们接下来使用带有 BY 语句的 PROC REG 命令，对包含在 **out_imputed** 数据集中的五个插补重复数据集分别执行五次回归，每次对应一个数据集。

以下 PROC REG 代码展示了如何创建一个输出数据集，该数据集包含回归模型参数估计及其标准误，以及用于后续与 PROC MIANALYZE 配合使用的协方差信息。PROC REG 生成一个估计（EST）数据集，其中包含回归分析五次重复中每一次的回归参数估计及相应的估计方差/协方差矩阵。（注：在此模型中，我们将分类


变量 BEDRM 作为连续变量。) Output 3.16 中 **out_est** 的打印输出突出了输出数据集的结构和内容。

```
proc reg data=out_imputed outest=out_est covout;
model price=sqfeet bedrm ;
by _imputation_;
run;

proc print data=out_est noobs;
run;
```

### 输出 3.16: out_est 数据集的打印输出

| _插补_ | _模型_ | _类型_ | _名称_ | _因变量_ | _RMSE_ | Intercept | sqfeet | bedrm | price |
|---|---|---|---|---|---|---|---|---|---|
| 1 | MODEL1 | PARMS | | price | 14522.58 | -10808.46 | 36.11 | 14327.12 | -1 |
| 1 | MODEL1 | COV | Intercept | price | 14522.58 | 223501660.32 | -51390.99 | -46905851.98 | . |
| 1 | MODEL1 | COV | sqfeet | price | 14522.58 | -51390.99 | 100.98 | -32156.92 | . |
| 1 | MODEL1 | COV | bedrm | price | 14522.58 | -46905851.98 | -32156.92 | 31331006.78 | . |
| 2 | MODEL1 | PARMS | | price | 11703.55 | 62.78 | 24.13 | 17230.59 | -1 |
| 2 | MODEL1 | COV | Intercept | price | 11703.55 | 149802816.01 | -35285.25 | -31495476.35 | . |
| 2 | MODEL1 | COV | sqfeet | price | 11703.55 | -35285.25 | 87.55 | -15651.18 | . |
| 2 | MODEL1 | COV | bedrm | price | 11703.55 | -31495476.35 | -15651.18 | 17953947.96 | . |
| 3 | MODEL1 | PARMS | | price | 11300.02 | -20228.70 | 53.61 | 7905.12 | -1 |
| 3 | MODEL1 | COV | Intercept | price | 11300.02 | 140871642.76 | -38427.78 | -26872765.51 | . |
| 3 | MODEL1 | COV | sqfeet | price | 11300.02 | -38427.78 | 89.04 | -20542.36 | . |
| 3 | MODEL1 | COV | bedrm | price | 11300.02 | -26872765.51 | -20542.36 | 18881527.76 | . |
| 4 | MODEL1 | PARMS | | price | 10738.47 | -29010.83 | 52.71 | 12419.83 | -1 |
| 4 | MODEL1 | COV | Intercept | price | 10738.47 | 124939291.43 | -27962.63 | -27057041.91 | . |
| 4 | MODEL1 | COV | sqfeet | price | 10738.47 | -27962.63 | 45.89 | -12370.44 | . |
| 4 | MODEL1 | COV | bedrm | price | 10738.47 | -27057041.91 | -12370.44 | 14865529.19 | . |
| 5 | MODEL1 | PARMS | | price | 16425.38 | -11052.24 | 33.01 | 16317.03 | -1 |
| 5 | MODEL1 | COV | Intercept | price | 16425.38 | 286040233.29 | -68640.78 | -58926105.94 | . |
| 5 | MODEL1 | COV | sqfeet | price | 16425.38 | -68640.78 | 140.26 | -44979.81 | . |
| 5 | MODEL1 | COV | bedrm | price | 16425.38 | -58926105.94 | -44979.81 | 41403534.08 | . |

从输出 3.16 中，首先注意 _类型_=PARMS 行包含每次重复的协变量的估计回归参数。还要注意，五个回归模型的估计参数值有所不同。例如，对于重复 1 (_插补_=1)，SQFEET 的参数估计值为 36.11，重复 2 为 24.13，重复 3 为 53.61，重复 4 为 52.71，重复 5 为 33.01。其他估计值（BEDRM）在 M=5 次重复中显示出类似的波动。附加行包含回归参数估计值的协方差矩阵信息（在本示例中为 3 x 3 矩阵），由五个 MI 重复的 _类型_=COV 标识。协方差信息最终将用于 PROC MIANALYZE 来估计方差。

我们分析计划的第三步也是最后一步是使用 PROC MIANALYZE 合并这五组回归估计值，以生成回归模型参数、其标准误以及真实参数值的 95% 置信区间的最终 MI 估计值。对于此步骤，来自 MI 重复数据集（第二步）的 PROC REG 分析的 out_est 数据集被用作 PROC MIANALYZE 的输入。

以下代码演示了使用 PROC MIANALYZE 合并 MI 重复估计值，以生成回归模型参数的最终 MI 估计值、标准误和置信区间。使用 MODELEFFECTS 语句（包括截距，后跟模型预测器）声明模型中使用的效应。EST（估计）类型的数据集（此处命名为 out_est）既包括所需的参数估计值（_类型_=PARMS），也包括 PROC MIANALYZE 完成此线性回归模型 MI 分析所需的回归参数协方差矩阵（_类型_=COV）。在本示例中，我们使用估计类型的输出数据集供 PROC MIANALYZE 使用，但许多其他类型的数据集也适合作为 PROC MIANALYZE 的输入。第 4 章至第 7 章以及第 8 章中有大量此过程的实际示例，第 8 章对此特定问题提供了更多细节。

```
proc mianalyze data=out_est;
modeleffects intercept sqfeet bedrm;
run;
```

### 输出 3.17: 来自 PROC MIANALYZE 的方差信息和参数估计值

| 数据集 | WORK.OUT_EST |
|---|---|
| 插补次数 | 5 |

| 参数 | 组间 | 组内 | 总计 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| 截距 | 120135888 | 185031129 | 328194195 | 20.857 | 0.779129 | 0.485047 | 0.911569 |
| sqfeet | 165.620240 | 82.743719 | 281.495207 | 8.0238 | 2.402013 | 0.759385 | 0.886146 |
| bedrm | 13727717 | 24887201 | 41359806 | 25.217 | 0.661891 | 0.440928 | 0.918981 |

| 参数 | 估计值 | 标准误 | 95% 置信区间下限 | 95% 置信区间上限 | DF | 最小值 | 最大值 | Theta0 | H0: Parameter=Theta0 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|---|
| 截距 | -14207 | 18144 | -51955.1 | 23540.16 | 20.857 | -29011 | 52.783534 | 0 | -0.78 | 0.4424 |
| sqfeet | 39.914437 | 16.777819 | 1.2 | 78.58 | 8.0238 | 24.130384 | 53.6066580 | 0 | 2.38 | 0.0445 |
| bedrm | 13640 | 6431.158980 | 400.5 | 26879.38 | 25.217 | 7905.117794 | 17231 | 0 | 2.12 | 0.0439 |

输出 3.17 包含 PROC MIANALYZE 的标准输出。每个参数包含的关键估计值有组间方差、组内方差和总方差；方差的相对增加（由于插补）；相对效率；以及缺失信息比例。请注意，即使某个特定变量没有缺失数据，每个预测变量的回归参数也有 RE 和缺失信息比例的值。这是因为回归系数的估计包括该变量与 PRICE 和 SQFEET 的协方差，而这两个变量存在缺失数据。

五个回归的参数估计值被平均，相关的标准误考虑了插补变异性。这些估计值将以线性回归的常规方式进行解释，但请记住，这些估计值是在 M 个插补数据集上平均的。SQFEET（房屋面积的度量）的估计系数意味着，房屋面积每增加一平方英尺，房价大约增加 39.91 美元。此外，每增加一个卧室，房价大约增加 13,640 美元，且始终保持其他所有协变量不变。两个预测变量在 alpha=.05 水平上均具有统计显著性。

## 3.9 总结

本章提供了在 SAS 中规划和执行多重插补会话时所需的初步数据检查清单和 MI 步骤序列。在掌握了这些背景知识和入门示例后，我们现在可以转向 MI 方法在估计和推断方面的更复杂应用。

# 第 4 章：复杂样本调查数据分析的多重插补

- 4.1 多重插补与信息性数据收集设计
- 4.2 复杂样本调查
- 4.3 在 MI 插补步骤中纳入复杂样本设计
- 4.4 在 MI 分析和推断步骤中纳入复杂样本设计
- 4.5 复杂样本设计数据集子群体的 MI 插补和分析
- 4.6 总结

## 4.1 多重插补与信息性数据收集设计

使用 SAS 进行多重插补的一般介绍（第 2 章）以及在 SAS 中进行实际 MI 分析的准备（第 3 章）侧重于要插补的变量类型、缺失数据的模式和数量，以及插补模型中明示或隐含的统计分布假设。到目前为止，我们并未真正考虑数据最初是如何收集的，或者是否应将数据收集设计（例如，样本调查、随机临床试验或基因检测）的信息纳入插补或分析步骤。最简单的实验或试验会将受试者随机分配到治疗组和对照组。病例/对照研究的观察值将按结果分层，并试图建立



与结局的先前暴露和风险因素的关联。遗传学中的全基因组关联研究（GWAS）基于在基因组中按结构化方式抽取的观察到的单核苷酸多态性（SNPs）。多层数据收集、随机集群试验和许多人口调查收集关于观察单元集群的数据，这些集群对感兴趣变量具有组内（类内）相关性。包含分层和聚类等特征的复杂样本调查设计可能需要针对个案的加权，以解释观察单元的样本选择和响应概率的差异。

超出本书范围，无法详述 MI 技术应用于此类潜在“信息性”数据收集设计的所有众多应用。然而，我们确实希望读者认识到，数据收集设计的特征通常很重要，在许多情况下，将这些设计特征纳入三个 MI 步骤（插补、估计和推断）是合适的。我们将读者引向统计文献中关于将 MI 应用于随机试验（Taylor and Zhou 2009）、随机集群试验（Andridge and Little 2011）、多层数据收集（van Buuren 2011）和遗传研究（例如，Guex, Migliavacca, and Xenarios 2010; Marchini et al. 2007）的特殊方法的众多优秀综述文章。

在本章中，我们特别关注复杂样本调查数据的 MI——这种观察性数据收集设计广泛应用于社会科学、教育、健康、农业、自然资源和商业等领域的描述性和分析性研究。

在进行调查和其他类型研究数据的 MI 分析时，区分数据收集设计在估计和推断中可能“信息性”的两种方式很重要。首先，可能需要关于研究设计的信息才能正确分析完整样本数据。例如，从复杂样本调查中无偏估计总体均值通常需要加权估计。为了获得该均值估计的标准误差和置信区间的稳健估计，设计分层和聚类的信息是 Taylor 级数或重复复制方差估计方法的必要输入。在本文呈现的基于调查的示例中，我们假设复杂样本设计是“信息性”的，并且必须纳入样本调查数据分析的 MI 方法中。出于这个原因，在 MI 过程的步骤 2 中，使用 SAS SURVEY 过程来分析由 PROC MI 生成的已完成数据集。此外，在步骤 3 MI“合并”步骤中，使用 EDF= 选项来反映每次 MI 重复的近似完整数据自由度。

相关问题是，在给定底层数据的情况下，研究设计是否也对“非响应”具有“信息性”——也就是说，设计本身是否在缺失数据机制及其产生的缺失数据模式中发挥作用？例如，如果健康与退休调查中收入变量产生条目缺失数据的机制在纽约和威斯康星州样本受试者的分层中有所不同，我们是否需要在插补模型中包含纽约或威斯康星州分层居住指标，以正确捕捉分层特定效应？分配给数据集中每个病例的分析权重是否也预测收入变量的缺失值？仅根据观察到的研究数据，这些问题很难甚至不可能回答。答案可能因所考虑的单个变量而异。与完整数据的基于设计的估计不同，后者有长期的理论和实践指导我们如何将设计特征纳入估计和推断（Heeringa, West, and Berglund 2010），只有有限的实证研究（Reiter, Raghunathan, and Kinney 2006; Schenker et al. 2006）指导我们如何将设计特征纳入缺失数据的插补。在本章和全文中，我们假设研究设计特征实际上对生成研究测量中缺失数据的机制具有“信息性”。因此，我们认为当前最佳实践是将这些设计变量包含在插补过程本身中（MI 过程的步骤 1）。第 4.3 节概述并在第 4.4 节示例中说明的方法基于当前文献和该主题 MI 领域领先专家的建议。随着时间的推移，我们预计该领域将有新的工作，并鼓励读者查阅本卷的配套网站

## 4.2 复杂样本调查

大多数调查都基于具有一个或多个复杂特征的样本设计，包括分层、抽样元素的聚类以及加权，以补偿样本纳入概率或差异性响应的变化（Heeringa, West, and Berglund 2010）。为了说明在 MI 模型中包含复杂样本设计特征的方法，请考虑国家健康和营养检查调查（NHANES）2009–2010——这是关于美国家庭人口健康及健康相关特征的最广泛分析的信息来源之一。NHANES 基于多阶段分层、聚类的人口样本设计。对于每个 NHANES 两年数据收集周期，NHANES 样本的第一阶段将所有美国家庭分配给 15 个不同的、不重叠的分层中的 1 个。NHANES 分层基于美国地理区域的一组固定的广泛特征定义，包括国家地区、城乡特征以及居民人口的规模和特征。从 15 个分层中的每一个，选择 2 个（2009–2010 年一个分层中为 3 个）初级抽样单位（PSUs）进入双年样本。每个 PSU 是地理定义的家庭群组（例如，美国县）。每个 PSU 选定家庭的“最终集群”样本是通过两个额外的嵌套聚类抽样层级识别的（例如，在选定的 PSU 内抽样街区，在抽样街区内抽样家庭）。在样本家庭内，NHANES 对指定类型的个人（例如，残疾人）进行超抽样，以确保重要子群体独立分析的最小样本量。NHANES 数据集包括分析权重变量，旨在补偿家庭成员的这些差异纳入概率，并调整对基本健康访谈或医学检查中心（MEC）阶段数据收集的差异性非响应。尽管年龄、性别和教育程度等关键 NHANES 人口统计调查变量的缺失观察百分比通常较低（<1–2%），但收入或生理测量等重要实质性变量的缺失数据比率可能很高。

在以下各节中，我们将使用 NHANES 2009–2010 的数据，以说明我们目前认为在 SAS 中对复杂样本调查数据集进行多重插补分析的最佳实用方法。如第 4.1 节所述，在这样做时，我们承认这是一个在理论和实践方面仍在进行重大发展的领域。

## 4.3 在 MI 插补步骤中纳入复杂样本设计

Don Rubin 对复杂样本 MI 提供了以下指导：“至少，主要聚类和分层指标以及样本设计权重（或进入样本的估计倾向得分）应包含在插补模型中。包含不重要预测因子时可能损失的精度，通常是为所得多重插补数据库的一般有效性所付出的微小代价”（1996, 478–479）。

那么，我们如何在 MI 插补模型中纳入“设计”呢？

当然，对复杂样本调查数据进行多重插补的最简单方法是忽略样本设计特征。从插补模型中省略分层、聚类和权重等设计属性，假设这些特征对产生缺失值的响应机制不具信息性。不幸的是，在观察性调查数据集中，这些是不可检验的假设，尤其是当我们考虑数据用户在分析像 NHANES 这样的大型多用途数据集时可能考虑的许多调查变量、统计估计和分析领域时。

暂时搁置分析权重的问题，将复杂样本分层和聚类与特定感兴趣结果变量 y 的关系建模的自然方法是通过广义线性混合模型，或者更具体地说，是“多层”模型。





在这个框架中，被调查个体（例如，NHANES 舒张压测量值）的 $y$ 值（或 $y$ 的函数）对具有实质性意义的协变量（$x$）的固定效应、个体所属设计分层的固定效应（$\gamma_{str}$）以及嵌套于分层之内的 PSU 聚类的随机效应（$u_{cl(str)}$）进行回归。观测单位（索引为“$i$”）嵌套于聚类（$cl$）和分层（$str$）之中：

```
$y_i = \beta x_i + \gamma_{str,i} + u_{cl(str)i} + \epsilon_{i(str,cl)}$
```

从理论上讲，层次贝叶斯方法是在该混合效应回归模型下对 $y$ 的缺失值进行多重插补的一种灵活方法选择。对这些方法的研究仍在进行中（Gelman et al. 1995; van Buuren, 2011），但迄今为止，实证研究和模拟研究尚未为我们提供关于如何在一般实践中应用该方法的明确指导，PROC MI 也无法实现这种用于复杂样本调查数据多重插补的高度复杂的方法。

遵循 Reiter, Raghunathan, and Kinney (2006)、Schenker et al. (2006) 和 Rubin (1996)，本文所有调查数据示例中将采用的做法是在插补模型中将复杂样本设计的分层、聚类和权重作为固定效应纳入。不幸的是，对于具有多分层且每个分层包含两个或更多聚类的复杂样本设计，采用带有分层虚拟变量以及分层与聚类虚拟变量交互项的完整“固定效应”规范（以反映聚类在分层内的嵌套关系）可能需要估计过多参数，导致模型拟合不稳定或收敛失败。该方法可能适用于仅有 H=15 个一级分层的 NHANES。然而，当将针对复杂样本设计特征的完全指定固定效应模型应用于基于国家共病调查-复制（NCS-R，H=42 个一级分层）或健康与退休调查（HRS，H=56）的 MI 示例时，模型拟合更有可能变得不稳定或失败。

从实证角度看，以下简化模型（仅包含权重的固定效应以及分层 × 聚类交互项）表现良好，通常能避免在估计设计参数的完整固定效应模型时有时会遇到的不稳定性问题：

```
y_i = \beta x_i + \delta w_i + \gamma_{\text{strata x cluster,i}} + \epsilon_i
where :
W_i = the survey analysis weight for case i = 1,..., n;
\gamma_{\text{strata x cluster,i}} = fixed effect corresponding to the stratum / cluster to which the case belongs.
```

上述表达式代表了我们将在本文中用于所有基于复杂样本数据的 PROC MI 示例的设计变量虚拟变量编码的一般形式。将此方法用于在 SAS MI 过程中纳入复杂设计的实现非常直接。我们将在此使用 NHANES 2009–2010 数据集进行说明。

在本示例中，我们的分析目标是基于 2009–2010 年 NHANES 家庭访谈样本中受访者的数据，估计美国所有年龄段男性和女性的家庭收入与贫困线比率（INDFMPIR）的均值。插补模型中包含的其他 NHANES 协变量为：性别（RIAGENDR）、年龄（RIDAGEYR）以及种族/族裔（RIDRETH1）。我们首先根据前文关于在插补模型中纳入设计变量和分析权重的建议，概述并执行分析步骤。然后我们对 MI 分析进行两次复制：一次是在指定插补模型时忽略设计变量和权重，另一次是在插补模型中包含分层和聚类，但使用 PROC MI 中的 FREQ 语句将权重纳入用于推导预测分布中回归和判别分类参数的估计公式中。本示例通过比较这三种处理设计变量的方法的结果，展示了最终结果对插补过程中设计变量处理方式的示例特异性敏感性。

我们通过创建一个新的分类变量来开始对 NHANES 数据的 MI 分析，该变量是公共用户数据集中提供的 NHANES 一级分层和聚类代码的组合。下面的语句是较大数据步骤的一部分，但展示了如何轻松创建组合变量：

```
descode=sdmvstra*10 + sdmvpsu;
```

我们说明了一种方法：将两位分层代码（SDMVSTRA）和一位 PSU 或聚类代码（SDMVPSU）连接起来，创建一个新变量（DESCODE），该变量对每个分层和 PSU 代码组合具有一个分类级别。（任何可比的程序都可以，只要它为每个分层和聚类组合生成唯一类别。）只要复杂设计变量上没有缺失数据，此方法效果良好。如果在这些关键变量中的任何一个或调查权重上发现缺失数据，在进行多重插补之前**必须**解决此问题。

在本示例中，采用 PROC MI 的单调回归方法对家庭收入与贫困比率变量 INDFMPIR 的缺失值进行插补。除了其他分类预测变量外，构建的 DESCODE 在 CLASS 语句中声明，以确保 SAS 会为每个分层和聚类组合生成所需的虚拟变量。DESCODE 变量和连续的 NHANES 访谈权重变量（WTINT2YR）包含在 PROC MI VAR 语句中，以确保它们将被用作收入与贫困比率缺失值回归插补中的预测变量。

与往常一样，我们首先使用带有 NIMPUTE=0 选项和 VAR 语句的 PROC MI 检查所选变量的缺失数据模式。

```
proc mi data=c4_ex1 nimpute=0;
var riagendr ridreth1 ridageyr descode wtint2yr
indfmpir;
run;
```

输出 4.1：NHANES 2009–2010 子集的缺失数据模式

| 组 | RIAGENDR | RIDRETH1 | RIDAGEYR | descode | WTINT2YR | INDFMPIR | 频数 | 百分比 | RIAGENDR | RIDRETH1 | RIDAGEYR | descode | WTINT2YR | INDFMPIR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | X | X | X | 9641 | 90.55 | 1.951020 | 2.773823 | 32.324614 | 815.404675 | 22677 | 2.228267 |
| 2 | X | X | X | X | X | . | 996 | 9.45 | 1.522916 | 2.499588 | 32.245840 | 822.371464 | 24223 | . |

由于缺失数据模式显示（输出 4.1）显示出单调缺失数据结构，因此使用带有单调回归方法的 PROC MI 对 INDFMPIR 变量的缺失数据进行插补。插补模型中包括性别、种族/族裔、年龄、组合设计变量以及两年访谈权重。

```
proc mi data=c4_ex1 nimpute=5 seed=41
out=nhanes0910_fullcomplex_reg;
class riagendr ridreth1 ridageyr descode;
monotone regression (indfmpir);
var riagendr ridreth1 ridageyr descode wtint2yr
indfmpir;
run;
```

五次（NIMPUTE=5）重复的插补 NHANES 数据集被写入工作输出文件 nhanes0910_fullcomplex_reg。

## 4.4 在 MI 分析和推断步骤中纳入复杂样本设计

复杂样本数据对确保 MI 分析步骤中生成的估计值及其相关推断具有稳健性并能正确反映分层、聚类和加权的影响提出了两项特殊要求。这两项要求是：1) 应使用适当的 SAS SURVEY 过程为每个 m=1,...,M 重复插补数据集生成所需的估计值和标准误；2) 必须在 PROC MIANALYZE 中使用 EDF 选项，以确保正确确定用于构建感兴趣总体统计量的 MI 置信区间的完整数据自由度。

我们演示使用 SURVEYMEANS 过程为比率生成性别特异的均值和标准误：



上述PROC MI生成的五个插补数据集中，家庭收入与贫困线的比值。通过使用SURVEYMEANS过程，我们确保生成的（并随后输入到PROC MIANALYZE的）“插补内”估计值和标准误是一致的，并正确反映复杂样本设计特征对这些估计值精度的影响。

访谈权重在WEIGHT语句中用于正确加权人口估计。BY _IMPUTATION_ 语句请求对每个插补重复数据集进行单独分析。子群变量，性别（RIAGENDR），编码为1=男性和2=女性，并在DOMAIN语句中指定，以确保使用无条件而非条件的子群估计方法（West, Berglund, and Heeringa, 2008）。最后，ODS OUTPUT DOMAIN语句生成一个数据集，包含每个插补重复m=1,...,5以及两个感兴趣的子群领域（男性，女性）的估计值。

```
proc surveymeans data=nhanes0910_fullcomplex_reg;
strata sdmvstra; cluster sdmvpsu; weight wtint2yr;
by _imputation_;
domain riagendr;
var indfmpir;
ods output domain=nhanes0910_fullcomplex_reg_m;
run;
```

After running the above code, a warning appears in the SAS log that merits further explanation:

> 注意：BY语句为BY组提供完全分离的分析。它不提供统计上有效的子群或领域分析，其中子群中的单位总数不确定。如果您想进行领域分析，应将领域变量包含在DOMAIN语句中。

在此SURVEYMEANS分析中，BY语句用于请求对每个_IMPUTATION_重复进行单独分析。DOMAIN语句请求PROC SURVEYMEANS为每个重复生成女性和男性的正确基于设计的子群估计值。尽管警告可能看起来令人担忧，但我们正在分析MI数据集的每个重复，并正确使用DOMAIN语句来指定每次分析复制的子群估计值。因此，警告很重要，但在此特定示例中无需担心。

要查看PROC SURVEYMEANS的输出数据集，可使用PROC PRINT生成列表。

```
proc print data=nhanes0910_fullcomplex_reg_m;
run;
```

## 输出4.2：Nhanes0910_fullcomplex_reg_m数据集列表

| 观测 | 插补 | 领域标签 | RIAGENDR | 变量名 | 变量标签 | N | 均值 | 标准误 | 均值下置信限 | 均值上置信限 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 性别 | 1 | INDFMPIR | 家庭收入与贫困比 | 5228 | 2.991158 | 0.041168 | 2.98837110 | 3.03840552 |
| 2 | 1 | 性别 | 2 | INDFMPIR | 家庭收入与贫困比 | 5312 | 2.747056 | 0.048043 | 2.64521001 | 2.84890054 |
| 3 | 2 | 性别 | 1 | INDFMPIR | 家庭收入与贫困比 | 5228 | 2.952658 | 0.040709 | 2.80602860 | 3.03889999 |
| 4 | 2 | 性别 | 2 | INDFMPIR | 家庭收入与贫困比 | 5312 | 2.741644 | 0.048040 | 2.53980328 | 2.94348418 |
| 5 | 3 | 性别 | 1 | INDFMPIR | 家庭收入与贫困比 | 5228 | 2.945282 | 0.038605 | 2.83889518 | 3.02058638 |
| 6 | 3 | 性别 | 2 | INDFMPIR | 家庭收入与贫困比 | 5312 | 2.740546 | 0.050023 | 2.54000289 | 2.82008890 |
| 7 | 4 | 性别 | 1 | INDFMPIR | 家庭收入与贫困比 | 5228 | 2.947302 | 0.039129 | 2.89453538 | 3.03021038 |
| 8 | 4 | 性别 | 2 | INDFMPIR | 家庭收入与贫困比 | 5312 | 2.746252 | 0.044322 | 2.65128627 | 2.83918351 |
| 9 | 5 | 性别 | 1 | INDFMPIR | 家庭收入与贫困比 | 5228 | 2.990041 | 0.040782 | 2.88358861 | 3.02649501 |
| 10 | 5 | 性别 | 2 | INDFMPIR | 家庭收入与贫困比 | 5312 | 2.782410 | 0.047758 | 2.68116835 | 2.88365241 |

输出4.2突出了输出数据集的组织方式。变量VARNAME包含我们分析变量INDFMPIR的名称，而MI步骤3所需的其他变量是RIAGENDR和_IMPUTATION_。为了确保估计值按领域和MI重复顺序排列，我们按RIAGENDR和_IMPUTATION_排序。此步骤是PROC MIANALYZE正确合并这些分组内结果所必需的。

```
proc sort data=nhanes0910_fullcomplex_reg_m;
by riagendr _imputation_;
run;
```

此时，我们准备进行PROC MIANALYZE步骤。在此，我们使用EDF选项为NHANES 2009–2010复杂样本设计提供完整数据自由度。完整数据自由度的近似值使用以下表达式计算：df_complex=#PSUs-#Strata。该设计有31个PSU集群分配给15个一级分层，即df_NHANES=31-15=16。这种方法遵循计算多阶段复杂样本设计复杂样本自由度的“固定规则”（Korn and Graubard, 1999），也是SAS在其SURVEY过程中用于df近似的默认方法。在以下示例代码中指定EDF=16时，PROC MIANALYZE在应用Barnard和Rubin公式（参见第2.5.2节）以确定构建感兴趣人口统计量MI置信区间的适当自由度时，将使用设计校正的完整自由度。

```
proc mianalyze data=nhanes0910_fullcomplex_reg_m edf=16;
by riagendr; modeleffects mean; stderr stderr;
run;
```

按性别特定均值、标准误和置信区间的MI估计的PROC MIANALYZE结果汇总在输出4.3的初始列中。

接下来，为了与将设计变量作为固定效应纳入插补模型的推荐技术进行比较，我们重复插入和分析，但从插补模型中省略复杂样本设计变量和权重。我们仍然通过在PROC SURVEYMEANS分析中包含STRATA、CLUSTER和WEIGHT语句，并在PROC MIANALYZE语法中使用EDF=16选项，将这些设计变量纳入MI估计和推断步骤（步骤2和3）。这种策略允许评估设计和权重在插入过程中的影响。此分析的SAS代码如下所示。估计值、SEs和CIs在输出4.3中呈现。

```
proc mi data=c4_ex1 nimpute=5 seed=41
out=nhanes0910_nocomplex_reg;
class riagendr ridreth1;
monotone regression (indfmpir);
var riagendr ridreth1 ridageyr indfmpir;
run;
proc surveymeans data=nhanes0910_nocomplex_reg;
strata sdmvstra; cluster sdmvpsu; weight wtint2yr;
by _imputation;
domain riagendr;
var indfmpir;
ods output domain=nhanes0910_nocomplex_reg_m;
run;
proc sort data=nhanes0910_nocomplex_reg_m;
by varname riagendr _imputation_;
run;
proc mianalyze data=nhanes0910_nocomplex_reg_m edf=16;
by varname riagendr;
modeleffects mean;
stderr stderr;
run;
```

最后，扩展我们的比较或“敏感性”分析，我们测试第三种方法，在插补模型中使用DESCODE变量作为分类预测器，但在PROC MI的FREQ语句中使用访谈权重，而不是将其作为插补模型中的协变量。这种方法实际上是对MI过程P步骤中拟合的回归或判别分类模型的估计进行“加权”。由于FREQ语句仅允许整数权重，我们将WTINT2YR变量乘以1000的乘数因子以创建WTINT2YR_INT。（对权重的这种线性缩放会按乘数常数增加相对权重值，但不会对回归或分类模型参数的最终估计产生任何影响。）

```
wtint2yr_int=wtint2yr*1000;
```

MI步骤2和3的其余代码重复。此额外比较分析的结果也在输出4.3中呈现。

```
proc mi data=c4_ex1 nimpute=5 seed=41
out=nhanes0910_complex_freq_reg;
class riagendr ridreth1 descode;
```



```
monotone regression (indfmpir);
freq wtint2yr_int;
var riagendr ridreth1 ridageyr decode indfmpir;
run;

proc surveymeans data=nhanes0910_complex_freq_reg;
strata sdmvstra; cluster sdmvpsu; weight wtint2yr;
by _imputation_;
domain riagendr;
var indfmpir;
ods output domain=nhanes0910_complex_freq_reg_m;
run;

proc sort data=nhanes0910_complex_freq_reg_m;
by riagendr _imputation_;
run;

proc mianalyze data=nhanes0910_complex_freq_reg_m
edf=16;
by riagendr;
modeleffects mean;
stderr stderr;
run;
```

### Output 4.3: 性别特定的家庭收入贫困比估计值比较：与插补模型中设计表示与否，以及使用 FREQ 语句

| | 在插补模型中包含复杂样本设计变量和权重的模型 | | | | | 在插补模型中不包含复杂样本设计变量和权重的模型 | | | | | 在插补模型中包含复杂样本设计变量且权重在 FREQ 语句中的模型 | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 估计值 | 标准误 | 95% 置信区间 | | DF | 估计值 | 标准误 | 95% 置信区间 | | DF | 估计值 | 标准误 | 95% 置信区间 | | DF |
| 家庭收入贫困比 | | | | | | | | | | | | | | | |
| 男性 | 2.05 | 0.04 | 2.86 | 3.04 | 14.15 | 2.00 | 0.04 | 2.81 | 2.99 | 14.12 | 2.04 | 0.04 | 2.85 | 3.03 | 14.32 |
| 女性 | 2.72 | 0.05 | 2.84 | 2.85 | 13.78 | 2.71 | 0.05 | 2.51 | 2.81 | 14.02 | 2.74 | 0.05 | 2.54 | 2.85 | 14.32 |

Output 4.3 展示了 NHANES 2009–2010 复杂样本数据的三次多重插补（MI）分析结果。展示了三种不同复杂样本 MI 分析方法下，性别特定的家庭收入贫困线比率均值、其标准误和 95% 置信区间。与推荐方法相比，在指定插补模型时忽略复杂样本设计，对男性和女性家庭收入贫困比率的 NHANES 估计点估计值和置信区间有显著（但不显著）的影响。第二种替代方法，即在插补模型中将分层和聚类设计变量作为固定效应，并结合 FREQ 语句（用于加权估计），产生的估计值和 95% 置信区间与推荐方法非常相似。尽管在本示例问题中，将 NHANES 复杂样本设计变量纳入 MI 模型并未导致点估计或推断统计量在统计学上存在显著差异，但得出这些设计特征在所有 NHANES 调查数据的 MI 分析中“对缺失数据机制无信息量”的结论是不正确的。Reiter 和 Raghunathan（2007）表明，尤其是在较小样本问题中，当感兴趣变量的组内相关系数较高时（如教育或住房研究可能出现的情况），不应从插补模型中省略设计变量。我们对数据分析师的建议是，将设计变量纳入插补模型，但也应复制 Output 4.3 结果中所示的简单“敏感性分析”，以确定从插补模型中排除设计变量是否会显著改变估计值（即，暗示偏差）或从 MI 分析中得出的推断。

## 4.5 复杂样本设计数据集子群体的多重插补与分析

复杂样本数据的子群体分析需要特殊程序，以确保子群体观察值在设计分层和聚类中的分布，能在总体统计量或感兴趣模型参数的抽样方差和置信区间估计中得到正确反映（West, Berglund, 和 Heeringa, 2008）。直觉上，分析人员可能只需在 SAS 过程中使用 WHERE 语句（例如，WHERE AGE >= 8;），仅将较大数据集中的所需子群体病例作为输入纳入 SAS 过程。取决于子群体观察值在样本设计分层和聚类中的分布，仅仅对复杂样本数据进行“子集化”的方法可能导致方差和置信区间的有偏估计。使用 SAS SURVEY 过程估计均值或回归模型时，正确的子群体分析需要在 DOMAIN 语句（例如，DOMAIN RIAGENDR;）中指定子群体，而 PROC SURVEYFREQ 中正确的子群体分析要求定义子群体水平的分类变量作为 TABLES 语句中的第一个变量（例如，TABLES SUBPOP *AGECAT*RIAGENDR;）。

对于大多数子群体数据的多重插补分析，将使用所有样本数据进行多重插补，并对重复插补数据中的子群体观察值进行分析。在这种情况下，正确的方法是按照第 4.3 节所述进行常规 MI 插补步骤，然后在 SAS SURVEY 过程命令语法中纳入子群体规范（DOMAIN 语句或修改后的 TABLES 语句）。例如，第 4.4 节中的 PROC SURVEYMEANS 示例代码使用 DOMAIN 语句分别请求男性和女性的 NHANES 家庭收入贫困线比率的单独估计。DOMAIN 语句的一个特点是，针对用于定义感兴趣子群体的分类变量的每个水平都会生成输出。在分析仅关注一个子群体水平（例如，仅女性）的情况下，分析人员有两个选择：1）对女性和男性都执行步骤 3 MI 估计步骤——忽略后者的结果；或 2）使用 DATA 步骤在将估计输出文件输入 MI 估计步骤之前，从中删除男性的估计。第二种方法在第 5.4.1 节的 PROC SURVEYREG 示例中演示。

偶尔，出于各种原因，插补模型和 PROC MI 插补（步骤 1）必须限制为完整复杂样本数据集中的一部分病例。将 MI 插补步骤限制为一部分病例的主要原因是，待插补变量对被排除病例不适用。例如，将男性纳入评估女性怀孕经历变量的缺失数据插补中是不合适的。在 NHANES 2009–2010 医学检查中心（MEC）研究中，八岁以下儿童不测量血压。尽管在插补模型下在计算上可行，可以为年幼儿童“插补”血压，但这些儿童在观察过程中绝非随机缺失。因此，插补中分配的值将基于实际上在八岁及以上人群样本中观察到的关系进行外推。

在这种情况下，当插补限制为复杂样本数据集的子集时，我们建议使用以下修改后的程序，以确保后续分析（步骤 2）和子群体的 MI 估计（步骤 3）在方差和置信区间估计中正确反映完整的设计分层和聚类：

**预插补：** 使用随复杂样本数据集提供的完整样本权重、分层代码和聚类代码变量，对任意变量（例如，受试者年龄）进行完整样本 PROC SURVEYMEANS 分析。在 PROC SURVEYMEANS 命令行上指定 VARMETHOD=JK 和 (OUTWEIGHTS=) 选项，为完整样本数据生成 jackknife 重复复制（JRR）权重。使用 (OUTWEIGHTS=) 选项，SAS 将把 JRR 权重追加到您将用作 PROC MI 插补步骤输入的永久或工作 SAS 数据集。对完整复杂样本进行 PROC SURVEYMEANS 分析的唯一目的是生成并将 JRR 复制权重添加到 SAS 数据集。

**PROC MI 插补（步骤 1）：** 按照第 4.3 节所示为复杂样本指定 PROC MI 过程。在 PROC MI 命令序列中包含一个 WHERE 语句，以将插补限制为所需的子群体（例如，WHERE AGE >= 8;）。预插补步骤中生成的完整样本 JRR 复制权重将包含在 PROC MI 输出数据集中。

**SURVEY 过程对 MI 重复的分析（步骤 2）：** 使用适当的 SURVEY 过程指定对重复插补数据集所需的分析。通过在 PROC 语句中指定 VARMETHOD=JK 来覆盖默认的 Taylor 系列方差估计方法。在命令中同时插入 REPWEIGHTS 语句（例如，REPWEIGHTS REPWT_1-REPWGT_31;）和完整样本 WEIGHT 语句（例如，WEIGHT WTMEC2YR）



语法。REPWEIGHTS 语句中指定的复制权重是预插补步骤（上文）中生成的完整样本 JRR 复制权重变量。如果希望在已插补的病例子集（例如，年龄八岁及以上人员）内进行额外的亚组分析（例如，按男性和女性），请遵循标准程序并在 SURVEY 过程中包含 DOMAIN 语句（例如，DOMAIN RIAGENDR;）。

**PROC MIANALYZE 估计与推断（步骤 3）：** 按照上文第 4.4 节中描述的调查数据标准 PROC MIANALYZE 程序进行操作。

这一四步程序用于正确插补和分析复杂样本的受限子集数据，只需一次性添加预插补步骤，并对 PROC MI 和 SURVEY 分析程序进行微小修改即可。我们在 5.3.1、5.3.2、5.3.4、6.4.1 和 6.4.2 节的示例分析中详细说明了这一步骤序列。

## 4.6 总结

本章重点探讨了实验或观察数据收集设计在研究数据集中缺失观测值多重插补中的作用。特别强调了在使用 MI 和 MIANALYZE 程序进行 SAS MI 分析时，将复杂样本调查设计的特征纳入的实用方法。在后续章节中，本章描述的程序将用于所有基于复杂样本调查数据集（如 NHANES、NCS-R 或 HRS）的示例。

# 第 5 章：连续变量的多重插补

## 5.1 连续变量多重插补简介
### 5.2 任意缺失数据的连续变量插补
### 5.3 使用回归和预测均值匹配方法对具有混合协变量和单调缺失数据模式的连续变量进行插补
#### 5.3.1 使用回归方法对具有混合协变量和单调缺失数据模式的连续变量进行插补
#### 5.3.2 使用预测均值匹配方法对具有混合协变量和单调缺失数据模式的连续变量进行插补
### 5.4 使用 FCS 方法对具有任意缺失数据模式和混合协变量的连续变量进行插补
#### 5.4.1 使用 FCS 方法对具有任意缺失数据模式和混合协变量的连续变量进行插补
### 5.5 总结

### 5.1 连续变量多重插补简介

第 5 章包括本书前四章中介绍的概念和指南的应用。本章的重点是多重插补在连续变量缺失数据中的应用。如第 2 章所述，SAS PROC MI 提供了三种用于连续变量条目缺失数据多重插补的一般方法。对于真正的单调缺失数据模式，带线性回归或预测均值匹配技术的单调方法是插补带有缺失数据的连续变量缺失值的最佳方法。在缺失数据模式在技术上为任意（但近乎单调）的情况下，可以首先使用 MCMC 单调方法来“填充”缺失数据率非常低的变量的缺失值，从而有效地将问题转换为单调模式。然后可以应用单调方法来插补填充后的单调缺失数据模式中的其余变量。如果插补模型中的变量均为连续变量且近似服从多元正态分布，Y~ MVN (μ,Σ)，则可以使用 MCMC 方法进行后验模拟以获得缺失值的 MI 抽样。如果缺失数据模式为任意且插补模型包括带有缺失值的连续变量和分类变量的混合物，我们建议使用完全条件规范（FCS）方法来插补缺失数据。在 FCS 中，分析人员可以指定线性回归或预测均值匹配作为生成连续变量缺失值插补的技术。如第 6 章所述，FCS 和 MONOTONE 方法使用逻辑回归（二元、有序）或判别技术（名义类别）来插补插补模型中任何分类（分类）类型变量的缺失值。

我们的目标是展示 SAS 解决方案，以解决一系列涉及连续变量的示例缺失数据问题。每个示例都演示了 MI 的三步过程，并包括相关语法、输出和结果解释的讨论。第 5.2 节使用 MCMC 过程来说明一个数据集的完整多重插补分析，该数据集针对仅包含连续变量的插补模型具有简单但任意的缺失数据模式。使用回归和预测均值匹配两种技术，第 5.3 节说明了连续变量缺失值单调插补的步骤。第 5.4 节通过示例说明了在任意缺失数据模式下对连续变量缺失值进行插补的 FCS 方法。

## 5.2 任意缺失数据的连续变量插补

连续变量多重插补的第一个示例基于 1992 年美国职业棒球大联盟（MLB）薪资数据集，该数据集从 KEEL（基于进化学习的知识提取）（sci2s.ugr.es/keel/datasets.php 1991–1992）的回归数据集存储库下载。原始数据集为此示例进行了修改，以包含变量 SALARY（1992 年球员薪资的度量）和 STRIKE_OUTS（1992 年的三振次数）的缺失数据值。

本示例的重点包括使用 MCMC 方法对连续变量进行插补（步骤 1）、使用迹线图和 ACF 图评估 MCMC 收敛性、使用 PROC REG 对多重插补数据集进行线性回归分析（步骤 2）以及使用 PROC MIANALYZE 合并结果以形成多重插补估计和推断统计量（步骤 3）。

数据集 c5_ex1 包含 1992 年美国职业棒球大联盟球员（投手除外）的信息，包括薪资、各种绩效统计数据和仲裁资格数值变量。该数据集包含连续和分类数值变量。本示例中仅使用数值连续变量。

本练习的总体分析目标是估计球员薪资（以千美元计）对多项绩效指标（如打点、盗垒、三振和失误）的回归。我们首先概述选择纳入插补模型的变量。请回顾，插补模型中使用的变量集通常将大于实际用于插补数据集特定分析的变量。

- BATTING_AVERAGE: 打击率，连续且完全观测
- ON_BASE_PERCENTAGE: 上垒率，连续且完全观测
- RUNS: 得分数，连续且完全观测
- HITS: 安打数，连续且完全观测
- DOUBLES: 二垒安打数，连续且完全观测
- TRIPLES: 三垒安打数，连续且完全观测
- HOMERUNS: 本垒打数，连续且完全观测
- RUNS_BATTED_IN: 打点数，连续且完全观测
- WALKS: 四坏数，连续且完全观测
- STRIKE_OUTS: 三振数，连续且带有一些缺失数据
- STOLEN_BASES: 盗垒数，连续且完全观测
- ERRORS: 失误数，连续且数据完全观测
- SALARY: 1992 年薪资（千美元），连续且带有一些缺失数据

使用带 NIMPUTE=0 和 SIMPLE 选项的 PROC MI 对棒球数据进行初始探索性分析。探索步骤为我们提供了缺失数据数量和模式的摘要。

```
proc mi data=c5_ex1 nimpute=0 simple;
run;
```

输出 5.1：棒球数据集的缺失数据模式和组均值

| 模式 | 频数 | 百分比 | 组 | HITS | DOUBLES | TRIPLES | HOMERUNS | RUNS_BATTED_IN | WALKS | STRIKE_OUTS | STOLEN_BASES | ERRORS | SALARY |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 303 | 89.91 | 1 | X | X | X | X | X | X | X | X | X | X |
| 2 | 21 | 6.23 | 2 | X | X | X | X | X | X | X | X | X | . |
| 3 | 13 | 3.86 | 3 | X | X | X | X | X | X | X | X | . | X |

输出 5.1 包含一个网格，显示插补模型中包含的变量之间的缺失数据模式。GROUP 变量由 PROC MI 自动创建。它包含一个用于索引每个唯一缺失数据模式的值。在本示例中，有三个唯一组。组 1 包含 303（89.91%）条记录，所有变量的数据均完全观测；组 2 有 21（6.23%）条记录，除 SALARY 外所有变量的数据均完全观测；而组 3 有 13（3.86%）条记录



在 STRIKE_OUTS 上存在缺失数据。探索性输出的“组均值”部分包括按缺失数据分组的每个变量的估计均值。此输出验证棒球数据集有两个变量存在缺失数据，且具有任意的缺失数据模式。

以下 SAS PROC MI 代码演示了在多种选项和诊断工具下使用 MCMC 方法。MCMC 插补的命令语句包括指定种子值、10 次插补、使用 ROUND、MIN 和 MAX 选项，以及可用于评估 MCMC 收敛性的选定诊断图。我们使用 MIN= 和 MAX= 选项对薪水和三振次数的插补值设置边界。例如，我们将薪水（单位：千美元）的最小值设为 50，最大值设为观察到的最大值 6100。对于三振次数，最小值 1 和最大值 100 提供了逻辑边界。将插补限制在源自实际观察值的“边界”内，确实会将插补抽样限制在一个范围内，该范围可能略小于基于估计预测分布在理论上可能的范围。例如，缺失值球员的真实薪水高达 8000（即 8,000,000 美元）是完全可能的。因此，将插补限制在观察值范围内的做法可能会消除插补抽样产生某些值（例如 20 美元或 200,000,000 美元）的可能性，这些值虽然在统计上可能，但在现实世界中极不可能发生（至少对于 1992 年 MLB 薪水而言！）。我们应当注意，当在 MONOTONE 和 FCS 方法中使用预测均值匹配技术对连续变量进行插补时，实际插补是从相邻观察值进行的“抽样”，并且默认情况下限制在变量值的观察范围内。ROUND=1 选项将插补值四舍五入，以匹配原始数据集中薪水和三振次数观察值的小数位数。我们通过将多个统计量与 MCMC 迭代次数进行绘图来评估单链 MCMC 的收敛性。当 MCMC 算法收敛到所需的后验分布时，这些图应显示统计量围绕平均值的随机波动，随着迭代次数的增加。在收敛时，连续 MCMC 迭代的后验参数（即均值）抽样不应表现出模式（递增或递减趋势）。我们通过 SALARY 和 STRIKE_OUTS 的模拟后验均值迹线图来研究 MCMC 算法的收敛性。同样，如果已实现 MCMC 算法的后验收敛，则连续模拟参数值之间不应存在相关性。MCMC ACF() 选项将当前迭代和先前迭代值的滞后自相关与滞后期长度（默认最多滞后 20 次迭代）进行绘图。ODS GRAPHICS ON 语句启用 SAS 的内置绘图工具来显示这些图。

```
ods graphics on;
proc mi data=c5_ex1 out=outc5ex1 seed=192 nimpute=10
min=. . . . . . . . . 50 1
max=. . . . . . . . . 6100 100
round =1;
var Batting_average On_base_percentage Runs Hits
Doubles Triples HomeRuns
Runs_batted_in Walks Stolen_bases Errors salary
Strike_Outs;
mcmc plots=(trace(mean(salary) mean(strike_outs))
acf(mean(salary)
mean(strike_outs)));
run;
```

## 输出 5.2：来自 PROC MI 的模型信息

| | 模型信息 |
|---|---|
| 数据集 | WORK.C5_EX1 |
| 方法 | MCMC |
| 多重插补链 | 单链 |
| MCMC 的初始估计 | EM 后验众数 |
| 起始 | 起始值 |
| 前验 | Jeffreys |
| 插补次数 | 10 |
| 烧入迭代次数 | 200 |
| 迭代次数 | 100 |
| 随机数生成器种子 | 152 |

## 输出 5.3：来自 PROC MI 的方差信息和参数估计

| 变量 | 组间 | 组内 | 总 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| Salary | 142.385112 | 4498.135059 | 4642.736862 | 310.1 | 0.034908 | 0.033375 | 0.998614 |
| Strike_Outs | 0.038086 | 3.316038 | 3.357899 | 327.98 | 0.012627 | 0.012504 | 0.998751 |

| 变量 | 均值 | 标准误 | 95% 置信区间 | DF | 最小值 | 最大值 | Mu0 | H0: Mean=Mu0 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|
| Salary | 1267.427598 | 68.137630 | 1133.357 1401.498 | 310.1 | 1249.803798 | 1291.882493 | 0 | 18.80 | <.0001 |
| Strike_Outs | 56.674481 | 1.832473 | 53.070 60.279 | 327.98 | 56.492902 | 57.041543 | 0 | 30.93 | <.0001 |

输出 5.2 和 5.3 显示了由 PROC MI 生成的模型信息、方差信息和参数估计表。

模型信息表详细说明了所使用的方法（单链 MCMC）、用于链初始估计的 EM 算法、多元正态参数的默认 Jeffreys 前验、200 次烧入迭代、单链中每次重复插补之间相隔 100 次迭代、种子值为 192 以及插补重复次数（10）。

方差信息表提供了关于球员薪水和三振次数估计均值的 MI 方差成分估计的信息。初始列提供了球员薪水均值的 MI 估计的组间插补、组内插补和总方差估计。此输出表中包含的其他 MI 统计量包括相对效率（两个插补变量的 RE=0.99）、方差相对增加（RIV=0.03 和 0.01）以及缺失信息比例（FMI=0.03 和 0.01）。

PROC MI 输出中的参数估计表提供了 SALARY（1267.42）和 STRIKE_OUTS（56.67）均值的 MI 估计，以及来自多重插补数据集的标准误、95% 置信限及其他描述统计量。插补过程引入的变异性或不确定性通过使用组内和组间插补方差纳入这些估计中。默认的 Mu0=0 和用于检验 H0: Mean=Mu0 的 Student t 统计量，连同 p 值，用于指定和检验薪水和三振次数的均值等于 0 的原假设。在两种情况下，它们在 p 值 <.0001 时均与 0 有显著差异。

## 图 5.1：薪水迹线图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_124_0.png)

## 图 5.2：三振次数迹线图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_124_1.png)

图 5.1–5.2 通过绘制变量 SALARY 和 STRIKE_OUTS 的后验均值迹线图来评估 MCMC 收敛性。在每个图中，这些均值的值与 x 轴上的 200 次烧入迭代和分隔每次十次插补的 100 次迭代的迭代数进行绘制。图 5.1 和 5.2 均未在这些图中显示任何系统性模式。绘制的后验均值的随机性表明，对于本插补中使用的默认单链 MCMC 的收敛性或各个插补重复的抽样独立性，不应存在重大担忧。

## 图 5.3：薪水自相关图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_125_0.png)

## 图 5.4：三振次数自相关图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_125_1.png)

图 5.3 和 5.4 展示了 SALARY 和 STRIKE_OUTS 后验均值连续估计之间的滞后自相关。具体来说，Y 轴上绘制的自相关表示在定义的滞后间隔数（X 轴上的滞后长度）下，每个变量连续参数估计之间的关系。此处，我们使用默认的 20 个滞后自相关，尽管可以通过 NLAG= 选项进行更改。其他绘图选项设置为过程默认值。两个图均显示，在迭代周期中，1、2、...、20 长度滞后的后验均值自相关均可忽略不计，在零附近随机变化。这些图形结果还揭示，在初始烧入期完成后，MCMC 链的收敛性或插补值重复抽样的独立性均不存在问题。

如前所述，本练习的分析目标是基于包括 STRIKE_OUTS、RUNS_BATTED_IN、WALKS、STOLEN_BASES 和 ERRORS 在内的选定协变量，估计一个线性回归模型以预测球员 SALARY。我们现在使用 PROC REG 为 M=10 个插补数据集中的每一个估计单独的线性回归模型。我们使用 BY _IMPUTATION_ 语句为每次插补重复请求单独的回归，并通过在 PROC 语句上使用带有 COV 选项的 OUTEST=OUT_EST_C5EX1 创建一个输出数据集。该输出数据集包含十次回归分析中每一次的回归参数估计和协方差信息。输出数据集中包含的 _IMPUTATION_ 变量可用于识别各个 MI 重复回归分析的统计量。

```
proc reg data=outc5ex1 outest=out_est_c5ex1 covout;
   model salary =strike_outs runs_batted_in walks
   stolen_bases errors;
   by _imputation_;
   run;
```

## 输出 5.4：第一次插补重复数据集的回归输出





## REG过程

模型：MODEL1
因变量：Salary
插补次数=1

| 指标 | 值 |
|---|---|
| 读取的观测值数量 | 337 |
| 使用的观测值数量 | 337 |

### 方差分析

| 来源 | DF | 平方和 | 均方 | F值 | Pr > F |
|---|---|---|---|---|---|
| 模型 | 5 | 253049493 | 50609899 | 86.23 | <.0001 |
| 误差 | 331 | 262953271 | 764209 | | |
| 校正后的总计 | 338 | 506002765 | | | |

| 根均方误差 | 874.19084 | R平方 | 0.5001 |
|---|---|---|---|
| 因变量均值 | 1260.39763 | 调整后R平方 | 0.4925 |
| 变异系数 | 69.35832 | | |

| 变量 | DF | 参数估计 | 标准误 | t值 | Pr > |t| |
|---|---|---|---|---|---|
| 截距 | 1 | 188.69012 | 100.53166 | 1.88 | 0.0614 |
| Strike_Outs | 1 | -9.85895 | 2.24949 | -4.38 | <.0001 |
| Runs_batted_in | 1 | 30.43928 | 2.77329 | 10.98 | <.0001 |
| Walks | 1 | 8.94683 | 3.01463 | 2.97 | 0.0032 |
| Stolen_bases | 1 | 13.65555 | 4.44081 | 3.08 | 0.0023 |
| Errors | 1 | -20.23032 | 8.52049 | -2.37 | 0.0182 |

输出 5.4 仅展示了第一次插补重复的标准线性回归输出。如上所述，使用 BY _IMPUTATION_ 语句会为每个插补数据集生成类似的输出（此处未显示 2-10 的结果）。

以下 PROC PRINT 语法生成列表报告，并显示 PROC REG 输出到文件 out_est_c5ex1 的参数估计和协方差估计的结构及实际值。

```
proc print data=out_est_c5ex1;
run;
```

### 输出 5.5：来自 PROC REG 的估计输出数据集列表（仅第一次 MI 重复）

| Obs | _Imputation_ | _MODEL_ | _TYPE_ | _NAME_ | _DEPVAR_ | _RMSE_ | Intercept | Strike_Outs | Runs_batted_in | Walks | Stolen_bases | Errors | Salary |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | MODEL1 | PARMIS | | Salary | 874.191 | 158.059 | -9.6599 | 30.4335 | 8.9498 | 13.5556 | -20.230 | -1 |
| 2 | 1 | MODEL1 | COV | Intercept | Salary | 874.191 | 10102.062 | -71.7614 | -19.9334 | 28.6774 | -28.462 | -251.169 | . |
| 3 | 1 | MODEL1 | COV | Strike_Outs | Salary | 874.191 | -71.76 | 5.0602 | -3.1220 | -1.5350 | -1.1026 | -1.982 | . |
| 4 | 1 | MODEL1 | COV | Runs_batted_in | Salary | 874.191 | -19.38 | -3.1220 | 7.8911 | -3.9850 | 1.7324 | -2.499 | . |
| 5 | 1 | MODEL1 | COV | Walks | Salary | 874.191 | 28.68 | -1.9333 | -3.9850 | 9.0880 | -3.5834 | 0.348 | . |
| 6 | 1 | MODEL1 | COV | Stolen_bases | Salary | 874.191 | -28.46 | -1.1026 | 1.7324 | -3.5834 | 19.7268 | -3.538 | . |
| 7 | 1 | MODEL1 | COV | Errors | Salary | 874.191 | -251.17 | -1.9822 | -2.4994 | 0.3478 | -3.5382 | 72.599 | . |

输出 5.5 提供了 out_est_c5ex1 数据集的部分列表，包括参数估计和协方差。为节省空间，显示的输出再次仅限于适用于我们 10 个插补数据集中第一个的部分。关键变量是取值为 1–10 的 _IMPUTATION_、指定了因变量 SALARY 的 _DEPVAR_，以及 _RMSE_ 右侧列中的预测变量。将 OUTTEST 选项与 COVOUT 选项一起使用，可确保回归参数估计、残差方差 (_RMSE_) 以及回归参数估计的协方差信息均可供 PROC MIANALYZE 使用。

在对 MLB 野球薪资数据进行分析的第三个也是最后一个步骤中，我们使用带有 DATA=out_est_c5ex1 语句的 PROC MIANALYZE，并在 MODELEFFECTS 语句中列出包括截距在内的模型预测变量。这指示过程为我们的分析模型计算回归模型参数的 MI 估计值，以及它们的标准误和置信区间。MODELEFFECTS 语句中变量的顺序必须与 PROC REG 分析中使用的顺序一致，且截距始终列在第一位。

```
proc mianalyze data=out_est_c5ex1;
modeleffects intercept strike_outs runs_batted_in walks
stolen_bases errors;
run;
```

### 输出 5.6：模型和方差信息及参数估计

| 模型信息 |
|---|
| 数据集 | WORK.OUT_EST_C5EX1 |
| 插补次数 | 10 |

| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加量 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| intercept | 159.668190 | 10363 | 10538 | 32401 | 0.019549 | 0.018727 | 99.98330 |
| strike_outs | 0.291787 | 5.151487 | 5.474231 | 2916.8 | 0.062301 | 0.059366 | 99.94098 |
| runs_batted_in | 0.283153 | 7.896331 | 8.209780 | 6253.6 | 0.039432 | 0.038244 | 99.96190 |
| walks | 1.034493 | 9.225291 | 10.367234 | 747.01 | 0.123297 | 0.112137 | 99.868811 |
| stolen_bases | 5.504655 | 20.142126 | 26.198339 | 168.48 | 0.300803 | 0.240094 | 99.976554 |
| errors | 3.530391 | 74.354427 | 78.249027 | 3643.7 | 0.052298 | 0.050220 | 99.990003 |

| 参数 | 估计值 | 标准误 | 下限 | 上限 | DF | 最小值 | 最大值 | Theta0 | t for H0: Parameter=Theta0 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|---|
| intercept | 214.228620 | 102.856701 | 13.0179 | 415.4359 | 32401 | 188.680124 | 231.866874 | 0 | 2.08 | 0.0389 |
| strike_outs | -10.607717 | 2.339233 | -15.2548 | -6.0606 | 2916.6 | -11.561153 | -9.858949 | 0 | -4.56 | <.0001 |
| runs_batted_in | 30.576626 | 2.865271 | 24.9599 | 36.1937 | 6253.6 | 29.855707 | 31.562397 | 0 | 10.67 | <.0001 |
| walks | 9.114225 | 3.219619 | 2.7934 | 15.4353 | 747.01 | 7.462839 | 10.579511 | 0 | 2.83 | 0.0048 |
| stolen_bases | 12.862005 | 5.118431 | 2.7575 | 22.9665 | 168.48 | 9.189991 | 17.479649 | 0 | 2.51 | 0.0129 |
| errors | -16.733901 | 8.845509 | -34.0995 | 0.5887 | 3643.7 | -20.233024 | -14.681094 | 0 | -1.89 | 0.0583 |

输出 5.6 包含了 PROC MI ANALYZE 模型和方差信息，以及针对薪资对三振、打点、保送、盗垒和失误进行 MI 回归的参数估计表。MI 参数估计和 t 检验表明，打点、保送和盗垒对球员薪资有显著且正向的影响。每多一次失误预测薪资将损失约 16.75*1000 = 16,750 美元，每多一次三振预计会导致约 10,667 美元的薪资损失（在保持模型中所有其他预测变量不变的情况下）。MI Student t 检验表明，回归模型中的所有预测变量在 alpha=0.05 水平上均与零有显著差异（或近似显著）。

输出中的方差信息表汇总了估计线性回归参数的组内、组间和总方差的 MI 估计值。该表还提供了 PROC MI 方差比率类型统计量：RE 衡量使用有限（M=10）次与无限次 MI 重复的效率；以及 RIV 和 FMI 统计量，它们衡量由于缺失数据导致 MI 分析中估计值方差的增加或“信息损失”（相对于完全观测数据集的分析）。

## 5.3 使用回归和预测均值匹配方法对具有混合协变量和单调缺失数据模式的连续变量进行插补

本节介绍了一个示例，用于说明和比较回归法和预测均值匹配（PMM）插补方法，以对具有单调缺失数据模式且预测变量包含连续变量和分类变量混合的连续变量进行插补。5.3.1 节使用回归方法，而 5.3.2 节则使用 PMM 方法重复示例插补和分析。

这些示例应用中使用了 NHANES 2009–2010 调查的数据（存储在 c5_ex2 中）。插补侧重于年龄在 8 岁及以上并参与了医学检查部分（MEC）检查阶段的 NHANES 2009–2010 受访者。PROC MI 对缺失数据的插补将适用于所有符合条件的病例。然而，本练习的分析目标是估计 20 岁及以上人群按性别划分的平均血压和平均脉搏率。为了将最终分析限制在这些 20 岁以上的男性和女性子群中，我们将采用适用于复杂样本数据子群分析的估计方法（即，在 DOMAIN 语句中声明的子群）。

这些示例演示了用于对具有单调缺失数据模式的连续变量进行插补的两种适当方法。我们还演示了推荐的过程（参见第 4 章），即在插补模型中使用 WHERE 语句来纳入 NHANES 分析权重和设计变量。CLASS 语句将用于声明分类变量；带有 DOMAIN 语句的 SURVEYMEANS 过程将用于按性别和年龄对平均血压和脉搏进行复杂样本设计校正的分析。





感兴趣的组别；并且 EDF 选项将在 PROC MI ANALYZE 中用于指定 NHANES 复杂样本设计的近似完全数据自由度。

## 5.3.1 使用回归方法对具有混合协变量和单调缺失数据模式的连续变量进行插补

- 本示例中使用的 NHANES 2009–2010 变量如下：
  - **RIDRETH1**: 种族/族裔，无缺失数据的分类变量，类别为 1=墨西哥裔美国人，2=其他西班牙裔，3=非西班牙裔白人，4=非西班牙裔黑人，5=其他/多种族
  - **RIDAGEYR**: 年龄（岁），无缺失数据的连续变量，取值范围为 0-80，80+ 最高编码为 80 岁
  - **RIAGENDR**: 性别，无缺失数据的分类变量，1=男性，2=女性
  - **WTMEC2YR**: 用于分析 2 年期 MEC 数据的权重，无缺失数据的连续变量
  - **SDMVSTRA**: 复杂样本设计分层变量，无缺失数据的分类变量
  - **SDMVPSU**: 复杂样本设计 PSU 或聚类变量，无缺失数据的分类变量
  - **SDMVSTRA_SDMVPSU**: 组合复杂样本变量，无缺失数据的分类变量
  - **RIDSTATR**: 访谈状态，无缺失数据的分类变量，1=仅访谈，2=访谈和体检数据
  - **IMPUTE_BPXPLS**: 插补标志变量，1=插补值，0=观测值
  - **IMPUTE_BPXDI1_1**: 插补标志变量，1=插补值，0=观测值
  - **BPXPLS**: 每分钟脉搏次数，存在一些缺失数据的连续变量
  - **BPXDI1_1**: 重新编码的舒张压，值为 0 设为缺失，存在一些缺失数据的连续变量

按照我们的标准程序，我们首先对缺失数据的比率和模式进行分析。

```
proc mi nimpute=0 data=c5_ex2 simple;
where ridstatr=2 and ridageyr >=8;
var riagendr ridreth1 ridageyr wtmec2yr
sdmvstra_sdmvpsu bpxpls bpxdi1_1;
run;
```

在讨论缺失数据模式和比率之前，命令语法中 WHERE 语句的使用值得进一步说明。与许多复杂样本调查一样，NHANES 2009-2010 调查是按定义的部分收集的，例如一般健康史访谈、MEC 检查、实验室部分、饮食部分和受限访问问题。在使用调查各部分的数据时，关于哪些病例应当被插补或保留为有效缺失的决定会变得更加复杂。在本示例中，我们打算仅对那些本应提供脉搏率和血压测量值的受访者进行缺失数据插补，即年龄在 8 岁及以上且参与了 NHANES 调查 MEC 部分的人员。我们在以下代码中使用 WHERE 语句来定义这些病例（n=8,185）的工作数据集，并避免对年龄未满 8 岁或未参与体检的人员进行脉搏和血压插补。

由于我们将仅对 NHANES 2009–2010 完整复杂样本数据集的一个子集进行缺失数据插补，因此我们将使用第 4.5 节中概述的修正方法。我们采用一种策略，即受限的 PROC MI 输出数据集将包含基于完整样本 NHANES 2009–2010 数据集的删除重复复制（JRR）复制权重。这确保了 NHANES 2009–2010 的复杂样本设计表示不会因 WHERE 语句而失真，因此 SURVEY 过程分析的 JRR 方差估计将准确反映完整样本设计。同时，它允许在插补过程中使用数据记录子集，而不会牺牲正确的方差估计。请注意，仅当在源自复杂样本设计调查的缺失数据插补中使用数据记录子集时，才需要这些步骤。MI 过程的第三步不受此过程的影响，和往常一样，它将 SURVEY 过程分析的结果合并，以生成所需的 MI 估计值和置信区间。

### 输出 5.7：缺失数据模式

| 组 | RIAGENDR | RIDRETH1 | RIDAGEYR | RIDSTATR | sdmvstra_sdmvpsu | BPXPLS | BPXDI1_1 | 脉搏 | 百分比 | RIAGENDR | RIDRETH1 | RIDAGEYR | RIDSTATR | 组均值 | sdmvstra_sdmvpsu | BPXPLS | BPXDI1_1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| . | X | X | X | X | X | X | X | 748 | 91.15 | 1.000000 | 2.778302 | 0.100000 | 22784 | 81.944449 | 73.6724 | 8212309 |
| X | . | X | X | X | X | X | X | 277 | 4.40 | 1.000000 | 2.774444 | 0.100000 | 22784 | 81.756670 | 73.6724 | 8212309 |
| X | X | . | X | X | X | X | X | 249 | 4.30 | 1.000000 | 2.774444 | 0.100000 | 22784 | 81.756670 | 73.6724 | 8212309 |

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 | 缺失值计数 | 缺失值百分比 |
|---|---|---|---|---|---|---|---|
| RIAGENDR | 8185 | 1.50675 | 0.49496 | 1.000000 | 2.000000 | 0 | 0.00 |
| RIDRETH1 | 8185 | 2.71911 | 1.14461 | 1.000000 | 5.000000 | 0 | 0.00 |
| RIDAGEYR | 8185 | 4.00027 | 2.21643 | 0.500000 | 5.000000 | 0 | 0.00 |
| RIDSTATR | 8185 | 1.00000 | 0.00000 | 1.000000 | 1.000000 | 0 | 0.00 |
| sdmvstra_sdmvpsu | 8185 | 13.3086 | 11.2176 | 1.000000 | 28.000000 | 0 | 0.00 |
| BPXPLS | 785 | 73.507612 | 15.1220 | 40.000000 | 230.000000 | 429 | 5.24 |
| BPXDI1_1 | 749 | 80.163030 | 15.1038 | 2.000000 | 254.000000 | 729 | 8.97 |

对于年龄限制的数据集，输出 5.7 显示 BPXPLS（脉搏率）和 BPXDI1_1（舒张压）均存在缺失数据，而所有其他变量均完全观测（n=8,185）。此输出呈现一种单调缺失数据模式，缺失数据出现在上述两个连续变量上。请注意，从单变量统计输出可以看出，尽管 RIAGENDR、RIDRETH1 和 SDMVSTRA_SDMVPSU 是分类变量，但仍会生成单变量统计量。在下面使用单调方法的实际 PROC MI 运行中，这些变量在命令语法中被声明为 CLASS 变量，并在生成脉搏率和舒张压缺失数据插补的回归建模中相应处理。

在连续变量的回归插补中，一个常被忽略的步骤是对线性回归模型假设进行标准检查，包括：正态性、模型规范和回归诊断。当然，任何初步诊断都仅限于观测数据。但即使存在此限制，进行一些关于变量和模型属性的初步调查也很重要，以确保作为后续插补基础的估计回归以合理的方式符合模型的基本假设。

我们在此处不会展示针对脉搏率和舒张压候选回归模型的全面诊断调查。为演示目的，我们将检查这两个变量观测值的分布特性，以确立回归模型的正态性（或对称性）假设未被严重违反。图形显示是检查这些分布的良好选择，因此我们使用 PROC SGPLOT 生成带有正态密度曲线的未加权直方图。

```
title "Pulse Rate";
proc sgplot data=c5_ex2;
    where ridstatr=2 and ridageyr >=8;
    histogram bpxpls / nbins=100;
    density bpxpls;
run;
```

```
title "Diastolic Blood Pressure";
proc sgplot data=c5_ex2;
    where ridstatr=2 and ridageyr >=8;
    histogram bpxdi1_1 / nbins=100;
    density bpxdi1_1;
run;
```

### 图 5.5：脉搏率直方图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_135_0.png)

### 图 5.6：舒张压直方图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_136_0.png)

图 5.5 和 5.6 展示了观测脉搏率和舒张压测量值的直方图。尽管两个变量都不具有完美的正态分布，但观测值的分布并不高度不对称，且在单调回归插补过程中不会使用任何变换。

此处应当指出，这些探索性图形是未加权的，反映了 NHANES 2009–2010 MEC 数据集中 8 岁及以上观测样本病例的脉搏率和舒张压分布。由于不同人口统计群体受访者的样本选择概率存在差异，它们不等同于描述加权 NHANES 2009–2010 样本所代表的美国家庭人群中这些生理测量值估计分布的图形。

如上文所述，接下来我们将（从 PROC SURVEYMEANS 创建，尽管任何 SURVEY 过程均可）使用分层变量和聚类变量（SDMVSTRA 和 SDMVPSU）以及 MEC 2 年权重（WTMEC2YR）基于整个数据集创建复制权重。使用 VARMETHOD=JACKKNIFE (OUTWEIGHTS=) 选项的 PROC SURVEYMEANS 用于创建带有复制权重的输出数据集，以便在后续分析中使用删除重复复制方法而非默认的泰勒级数线性化方法对完成的数据集进行分析。我们还请求使用 OUTJKCOEFS=REPWT_COEF_C5_EX2 选项创建一个用于后续分析的删除系数输出数据集。




SURVEYMEANS 语句。这些系数用于正确调整为每个设计分层创建的“删除一”复制件计数的 JRR 方差估计。例如，NHANES 2009–2010 数据集每个分层有 2 或 3 个聚类，使用这些系数可确保方差不会被高估，因为 JRR 方差估计（VARMETHOD=JK）如果在 REPWEIGHTS 语句中未提供 JKCOEFS 选项的情况下提供了复制权重，则会将 JRR 系数默认值设为 1.0。

以下语法创建一个名为 repwt_c5_ex2 的数据集，该数据集包含数据集中已有的所有变量，以及名为 REPWT_1-REPWT_31 的复制权重。这些权重表示 NHANES 数据的分层和聚类，并专为与用于方差估计的 Jackknife 重复复制方法一起使用而设计。默认情况下，不带 VAR 语句的 SURVEYMEANS 过程将对数据集中的每个数值变量执行均值分析，同时创建复制权重（此处未显示结果）。由于我们主要使用该过程来生成供以后使用的复制权重，因此我们不关心任何特定变量的估计均值。作为检查，我们使用 PROC MEANS 来检查 31 个复制权重的均值分析结果。我们还包括 JK 系数的打印输出，然后在后续分析中直接使用这些值。

```
proc surveymeans data=c5_ex2 varmethod=jk
(outweights=repwt_c5_ex2
outjkcoefs=repwt_coef_c5_ex2);
strata sdmvstra; cluster sdmvpsu; weight wtmec2yr;
var ridageyr;
run;

proc means data=repwt_c5_ex2;
var repwt_1-repwt_31;
run;

proc print data=repwt_coef_c5_ex2;
run;
```

## 输出 5.8：Jackknife 复制权重的分布和 Jackknife 系数列表

| Variable | Label | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|---|
| RepWt_1 | 复制权重 | 10253 | 30175.67 | 27634.79 | 0 | 250841.69 |
| RepWt_2 | 复制权重 | 10253 | 28722.94 | 24450.60 | 0 | 243500.27 |
| RepWt_3 | 复制权重 | 10253 | 29596.16 | 27734.13 | 0 | 216097.02 |
| RepWt_4 | 复制权重 | 10253 | 29300.45 | 26771.12 | 0 | 219383.42 |
| RepWt_5 | 复制权重 | 10253 | 29581.36 | 27179.80 | 0 | 217518.30 |
| RepWt_6 | 复制权重 | 10253 | 29617.25 | 28336.60 | 0 | 290634.34 |
| RepWt_7 | 复制权重 | 10253 | 30059.69 | 26605.70 | 0 | 221306.53 |
| RepWt_8 | 复制权重 | 10253 | 28839.52 | 24813.10 | 0 | 164026.58 |
| RepWt_9 | 复制权重 | 10253 | 29615.31 | 26980.30 | 0 | 316299.34 |
| RepWt_10 | 复制权重 | 10253 | 29512.03 | 28395.06 | 0 | 291463.41 |
| RepWt_11 | 复制权重 | 10253 | 29564.72 | 26775.48 | 0 | 224549.62 |
| RepWt_12 | 复制权重 | 10253 | 29333.69 | 25791.86 | 0 | 159443.08 |
| RepWt_13 | 复制权重 | 10253 | 30224.28 | 27336.92 | 0 | 215062.26 |
| RepWt_14 | 复制权重 | 10253 | 29674.33 | 24418.54 | 0 | 190903.73 |
| RepWt_15 | 复制权重 | 10253 | 29440.93 | 25211.80 | 0 | 229237.26 |
| RepWt_16 | 复制权重 | 10253 | 29457.68 | 25336.57 | 0 | 190680.68 |
| RepWt_17 | 复制权重 | 10253 | 29320.32 | 26051.85 | 0 | 222826.59 |
| RepWt_18 | 复制权重 | 10253 | 29578.29 | 27023.78 | 0 | 228075.10 |
| RepWt_19 | 复制权重 | 10253 | 29363.90 | 24937.37 | 0 | 173156.65 |
| RepWt_20 | 复制权重 | 10253 | 29534.71 | 25141.36 | 0 | 159251.20 |
| RepWt_21 | 复制权重 | 10253 | 29487.71 | 25774.71 | 0 | 193074.44 |
| RepWt_22 | 复制权重 | 10253 | 29441.54 | 25385.09 | 0 | 170547.66 |
| RepWt_23 | 复制权重 | 10253 | 29229.77 | 24778.36 | 0 | 159146.92 |
| RepWt_24 | 复制权重 | 10253 | 29336.54 | 25056.82 | 0 | 158146.92 |
| RepWt_25 | 复制权重 | 10253 | 29781.60 | 25214.15 | 0 | 158146.92 |
| RepWt_26 | 复制权重 | 10253 | 29579.07 | 25360.67 | 0 | 191206.32 |
| RepWt_27 | 复制权重 | 10253 | 29319.54 | 25204.20 | 0 | 221647.48 |
| RepWt_28 | 复制权重 | 10253 | 29403.00 | 24785.94 | 0 | 173419.73 |
| RepWt_29 | 复制权重 | 10253 | 29495.61 | 24671.83 | 0 | 173726.30 |
| RepWt_30 | 复制权重 | 10253 | 29579.09 | 24476.93 | 0 | 158146.92 |
| RepWt_31 | 复制权重 | 10253 | 29319.81 | 24229.20 | 0 | 158146.92 |

| Obs | Replicate | Donor Stratum | JKCoefficient |
|-----|-----------|---------------|---------------|
| 1 | 1 | 1 | 0.50000 |
| 2 | 2 | 1 | 0.50000 |
| 3 | 3 | 2 | 0.50000 |
| 4 | 4 | 2 | 0.50000 |
| 5 | 5 | 3 | 0.50000 |
| 6 | 6 | 3 | 0.50000 |
| 7 | 7 | 4 | 0.50000 |
| 8 | 8 | 4 | 0.50000 |
| 9 | 9 | 5 | 0.50000 |
| 10 | 10 | 5 | 0.50000 |
| 11 | 11 | 6 | 0.50000 |
| 12 | 12 | 6 | 0.50000 |
| 13 | 13 | 7 | 0.50000 |
| 14 | 14 | 7 | 0.50000 |
| 15 | 15 | 8 | 0.50000 |
| 16 | 16 | 8 | 0.50000 |
| 17 | 17 | 9 | 0.50000 |
| 18 | 18 | 9 | 0.50000 |
| 19 | 19 | 10 | 0.50000 |
| 20 | 20 | 10 | 0.50000 |
| 21 | 21 | 11 | 0.50000 |
| 22 | 22 | 11 | 0.50000 |
| 23 | 23 | 12 | 0.66667 |
| 24 | 24 | 12 | 0.66667 |
| 25 | 25 | 12 | 0.66667 |
| 26 | 26 | 13 | 0.50000 |
| 27 | 27 | 13 | 0.50000 |
| 28 | 28 | 14 | 0.50000 |
| 29 | 29 | 14 | 0.50000 |
| 30 | 30 | 15 | 0.50000 |
| 31 | 31 | 15 | 0.50000 |

输出 5.8 提供了对复制权重分布的检查，以及 JK 系数值、复制件和捐赠分层的列表。结果表明，完成了常规访谈和 MEC 部分的 NHANES 调查的所有受访者（n=10,253）均已包含在内。如预期的 JRR 复制权重一样，值范围从最小值 0 到最大值 316293.84。对于所有拥有 2 个 PSU 的分层，JK 系数为 0.50；对于唯一拥有 3 个 PSU 的分层，JK 系数为 0.66667。

下面详细介绍的 PROC MI 插补语法包括使用 SEED 值、用于在插补模型中声明分类变量的 CLASS 语句、用于请求适用于具有单调缺失数据模式的连续变量的线性回归插补方法的 MONOTONE REGRESSION 语句，以及用于列出将在插补中使用的变量的 VAR 语句。如上文和第 4.5 节所述，WHERE 语句将插补限制为 8 岁及以上的 8,185 名受访者和 MEC 参与者。VAR 语句指定将在插补中使用的变量，其中 BPXPLS 和 BPXDI1_1 变量分别列在倒数第二位和最后一位。此顺序反映了数据的单调缺失数据模式。SDMVSTRA_SDMVPSU 和 WTMEC2YR 变量在插补模型中作为固定效应协变量，并在插补过程中考虑复杂样本设计和加权。五次插补的 NHANES 数据集重复存储在名为 c5ex2imp_reg 的输出数据集中。最后，REGRESSION 语句包括一个选项，用于列出两个插补变量的插补详细信息（DETAILS）。

```
proc mi data=repwt_c5_ex2 nimpute=5 seed=41
out=c5ex2imp_reg;
class sdmvstra_sdmvpsu ridrethl riagendr;
where ridageyr >=8 and ridstatr=2;
monotone regression (bpxpls bpxdi1_1/details);
var riagendr ridrethl ridageyr sdmvstra_sdmvpsu
wtmec2yr bpxpls bpxdi1_1;
run;
```

## 输出 5.9：舒张压回归模型详细信息

### 单调方法的回归模型

| Imputed Variable | Effect | RIDAGEYR | RIDRETH1 | sdmvstra_sdmvpsu | Obs-Data | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|---|---|---|
| bpxdi1_1 | 截距 | . | . | . | 0.05817 | 0.050746 | 0.045522 | 0.031294 | 0.046096 | 0.067816 |
| bpxdi1_1 | RIAGENDR | 1.000000 | . | . | 0.10214 | 0.106121 | 0.098549 | 0.103857 | 0.088496 | 0.101756 |
| bpxdi1_1 | RIDRETH1 | . | 1.000000 | . | 0.03525 | 0.041936 | 0.014047 | 0.069500 | 0.037533 | 0.031008 |
| bpxdi1_1 | RIDRETH1 | . | 2.000000 | . | 0.12624 | 0.167504 | 0.098469 | 0.101677 | 0.067603 | 0.172978 |
| bpxdi1_1 | RIDRETH1 | . | 3.000000 | . | -0.22586 | -0.230046 | -0.235201 | -0.191930 | -0.233806 | -0.223593 |
| bpxdi1_1 | RIDRETH1 | . | 4.000000 | . | 0.17378 | 0.148831 | 0.172018 | 0.142018 | 0.175245 | 0.190577 |
| bpxdi1_1 | RIDAGEYR | . | . | . | 0.32967 | 0.338203 | 0.337954 | 0.336333 | 0.334381 | 0.335288 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 751.000000 | 0.12446 | 0.071271 | 0.145010 | 0.078695 | 0.087909 | 0.143535 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 752.000000 | -0.08790 | -0.085747 | 0.007232 | -0.106451 | -0.139462 | -0.047740 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 761.000000 | -0.15192 | -0.107266 | -0.107643 | -0.149878 | -0.177398 | -0.152498 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 762.000000 | -0.17489 | -0.242590 | -0.282320 | -0.218285 | -0.119955 | -0.154322 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 771.000000 | -0.01360 | 0.058927 | 0.014650 | -0.050086 | 0.030237 | -0.032924 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 772.000000 | 0.00304 | -0.085454 | 0.034715 | 0.101192 | -0.044724 | -0.065947 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 781.000000 | 0.22099 | 0.273059 | 0.173874 | 0.219882 | 0.281614 | 0.246764 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 782.000000 | -0.52748 | -0.635224 | -0.497957 | -0.504819 | -0.442573 | -0.885857 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 791.000000 | 0.39669 | 0.325020 | 0.334058 | 0.359272 | 0.444172 | 0.424031 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 792.000000 | -0.27756 | -0.308571 | -0.284122 | -0.351211 | -0.142394 | -0.335984 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 801.000000 | 0.22094 | 0.219802 | 0.280652 | 0.250550 | 0.219821 | 0.246730 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 802.000000 | 0.13406 | 0.184131 | 0.132236 | 0.099128 | 0.075179 | 0.155389 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 811.000000 | 0.13252 | 0.129462 | 0.083594 | 0.134654 | 0.139707 | 0.070972 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 812.000000 | -0.15442 | -0.162753 | -0.166007 | -0.114287 | -0.181090 | -0.195838 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 821.000000 | -0.04672 | 0.025123 | 0.066856 | 0.047115 | -0.035416 | -0.095370 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 822.000000 | 0.28744 | 0.215214 | 0.377025 | 0.264907 | 0.308695 | 0.323267 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 831.000000 | 0.24619 | 0.152197 | 0.291122 | 0.237876 | 0.235160 | 0.292221 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 832.000000 | -0.11746 | -0.102978 | -0.125652 | -0.119458 | -0.052865 | -0.062336 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 841.000000 | 0.00622 | 0.081026 | 0.032835 | -0.005203 | -0.051420 | -0.128628 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 842.000000 | 0.15641 | 0.275240 | 0.113719 | 0.044848 | 0.133778 | 0.235921 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 851.000000 | -0.37862 | -0.363803 | -0.350520 | -0.352881 | -0.309030 | -0.321910 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 852.000000 | -0.98599 | -0.409195 | -0.418138 | -0.421144 | -0.426294 | -0.455171 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 861.000000 | 0.42594 | 0.349746 | 0.410397 | 0.495742 | 0.480535 | 0.513234 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 862.000000 | -0.05444 | 0.053915 | 0.029054 | -0.014217 | -0.039854 | -0.019461 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 863.000000 | 0.23387 | 0.139140 | 0.298472 | 0.193447 | 0.243580 | 0.246233 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 871.000000 | -0.10503 | -0.074334 | -0.118620 | -0.171549 | -0.186073 | -0.103365 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 872.000000 | 0.21681 | 0.246138 | 0.227286 | 0.227988 | 0.088788 | 0.233163 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 881.000000 | -0.06357 | -0.153005 | -0.094250 | -0.101897 | -0.050960 | -0.105352 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 882.000000 | -0.17564 | -0.162757 | -0.277046 | -0.148753 | -0.143788 | -0.123518 |
| bpxdi1_1 | sdmvstra_sdmvpsu | . | . | 891.000000 | -0.09679 | 0.085977 | -0.282330 | 0.002729 | -0.118295 | -0.075426 |
| bpxdi1_1 | WTMEC2YR | . | . | . | 0.21580 | 0.209152 | 0.193935 | 0.207039 | 0.206666 | 0.221398 |
| bpxdi1_1 | PUFPS | . | . | . | 0.08624 | 0.102070 | 0.105953 | 0.107394 | 0.100595 | 0.099007 |




## 输出 5.10：舒张压和脉搏率的方差信息和参数估计

| 变量 | 组间 | 组内 | 总计 | 自由度 | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| BPXPLS | 0.001775 | 0.019089 | 0.021219 | 378.74 | 0.111587 | 0.104866 | 0.979458 |
| bpxdi1_1 | 0.000695 | 0.022122 | 0.022956 | 2188.6 | 0.037706 | 0.036972 | 0.992680 |

| 变量 | 均值 | 标准误 | 95% 置信限 | | 自由度 | 最小值 | 最大值 | Mu0 | 原假设 H0: 均值=Mu0 下的 t 值 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|---|
| BPXPLS | 73.933400 | 0.145668 | 73.646898 | 74.219862 | 378.74 | 73.859955 | 73.984890 | 0 | 507.55 | <.0001 |
| bpxdi1_1 | 66.846870 | 0.151512 | 66.54975 | 67.14399 | 2188.6 | 66.806541 | 66.877380 | 0 | 441.20 | <.0001 |

输出 5.9 包含了通过向 MONOTONE 语句添加 DETAILS 选项请求的插补变量 BPXDI1_1 的详细回归模型输出。输出呈现了每个连续预测变量和分类变量每个水平（参考类别除外）的估计参数。

在输出 5.10 中，PROC MI 方差信息表显示两个插补变量的方差和缺失信息比例均有小幅增加。参数估计表呈现了平均脉搏率和舒张压的标准 MI 输出。不幸的是，PROC MI 生成的这些均值的默认 MI 估计值不是正确的加权均值，相应的方差和标准误估计值也不是，且推断统计量未正确调整 NHANES 的复杂样本设计。我们需要在 MI 重复估计（步骤 2）中使用 SURVEY 过程，并在 MI“合并”步骤（步骤 3）的 PROC MIANALYZE 中使用 EDF= 选项，以正确考虑复杂样本设计，并获得总体均值的无偏估计以及标准误、置信区间和检验统计量的正确估计。

在多重插补分析中，创建一个“插补标志”变量很有用，可用于以后区分 MI 数据集中哪些变量值是观察到的、哪些是缺失并随后被插补的。在本示例中，脉搏率和舒张压变量的两个二元“插补标志”在初步数据步骤中创建，并命名为 IMPUTE_BPXPLS 和 IMPUTE_BPXDI1_1。每个二元指标若该变量值已被插补则设为 1，若该值为观察到且因此未被插补则设为 0。运行 PROC MI 创建插补值后，比较插补值和观察值的分布（例如，均值、标准差、百分位数）很有用。为演示，我们使用 IMPUTE_BPXPLS 作为 CLASS 变量对 BPXPLS 进行均值分析。此检查主要用于确保插补均值与观察值没有极大差异。再次注意，此简单质量检查未使用 NHANES 分析权重，因此这些估计不应被解释为总体值的无偏估计。

```
proc means data=c5ex2imp_reg;
class impute_bpxpls;
var bpxpls;
run;
```

## 输出 5.11：按插补划分的插补和观察脉搏率均值

| 插补次数 | impute_bpxpls | 观测数 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 7836 | 7836 | 73.9073507 | 12.5108899 | 40.0000000 | 126.0000000 |
| | 1 | 349 | 349 | 74.7342272 | 12.6208907 | 39.3486965 | 113.8468622 |
| 2 | 0 | 7836 | 7836 | 73.9073507 | 12.5108899 | 40.0000000 | 126.0000000 |
| | 1 | 349 | 349 | 72.7958003 | 11.9594451 | 36.4251623 | 113.8987509 |
| 3 | 0 | 7836 | 7836 | 73.9073507 | 12.5108899 | 40.0000000 | 126.0000000 |
| | 1 | 349 | 349 | 75.0617496 | 12.3088268 | 41.7801505 | 102.3872486 |
| 4 | 0 | 7836 | 7836 | 73.9073507 | 12.5108899 | 40.0000000 | 126.0000000 |
| | 1 | 349 | 349 | 75.2568020 | 12.0942161 | 32.4587069 | 104.8681103 |
| 5 | 0 | 7836 | 7836 | 73.9073507 | 12.5108899 | 40.0000000 | 126.0000000 |
| | 1 | 349 | 349 | 74.7427787 | 12.1189954 | 41.5390764 | 107.4729807 |

输出 5.11 包含了按插补重复次数和插补标志（IMPUTE_BPXPLS）划分的脉搏率估计描述性统计量。在每个插补重复中，我们看到插补平均脉搏率与观察平均脉搏率之间只有微小差异。一般来说，PROC MI 中可用的插补方法假设缺失数据是由随机缺失（MAR）机制生成的。缺失数据率和底层真实值在研究人群的关键子群（例如，男性和女性、年轻人和老年人）之间可能会有很大差异。因此，合理地预期观察值和插补值的分布会有一些差异。不过，一般来说，任何变量的观察值和插补值的分布不应有极大差异。如果输出 5.11 所示形式的简单探索性分析显示集中趋势度量（均值、中位数）或分布极值（例如，第 95 百分位数、最大值）存在较大差异（观察值与插补值相比），则插补模型可能存在拟合不佳或缺少变量的问题。如果是这种情况，有必要对插补模型中包含的变量集或用于插补特定变量的回归或判别分类模型的具体形式进行更深入的调查。例如，如果用于插补 NHANES 舒张压变量 BPXDI1_1 的单调线性回归模型仅包含年龄（RIDAGEYR）的线性项，而年龄与该变量的关系实际上是凸二次形式，则插补值可能会高估老年年龄段的真实分布。为再次强调我们之前的观点，PROC MI 中可用的插补模型是强大的工具，但分析师仍有责任选择插补模型中包含的变量集，并为模型中每个变量指定正确的函数形式。

既然多重插补步骤已完成，我们现在转向分析目标，即估计 NHANES 受试者中年龄在 20 岁及以上且参与了 MEC 的子群体内按性别划分的平均脉搏率和舒张压。由于 NHANES 是复杂样本调查数据集，因此使用 PROC SURVEYMEANS 生成子群体均值及其标准误的估计值。在此步骤中，我们使用插补前通过 jackknife 重复复制方法生成的复制权重（REPWT_1-REPWT_31）用于方差估计，并结合 2 年 MEC 权重（WTMEC2YR）。jackknife 系数值直接插入 REPWEIGHTS 语句以突出实际值，且在复制次数较少时，这是一个可行的选项。对于较高的复制次数，使用输出数据集是向 SURVEY 过程提供系数的同样有效的方法。DOMAIN 语句中的规范（AGE20P*RIAGENDR）指示 PROC SURVEYMEANS 为年龄和性别子群体生成单独的估计值。此外，使用 BY _IMPUTATION_ 语句在每个插补数据集中生成单独的 SURVEYMEANS 分析。这是一个重要的区别。BY 语句用于处理整个重复数据集，而 DOMAIN 语句定义重复数据集内的子群体。

在以下代码中，我们使用 ODS OUTPUT DOMAIN=c5ex2imp_reg_m 创建一个包含域统计量的输出数据集，即每个五个插补数据集中每个域类别各水平的估计均值和设计校正标准误。命令语法中 PROC PRINT 语句的输出数据集输出 5.12 列表显示了 c5ex2imp_reg_m 的内容和结构。

```
proc surveymeans data=c5ex2imp_reg varmethod=jk;
repweights repwt_1-repwt_31 / jkcoefs= .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5
.5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .66667 .66667 .66667
.5 .5 .5 .5 .5 .5 ;
weight wtmec2yr;
by _imputation_;
domain age20p*riagendr;
var bpxpls bpxdi1_1;
ods output domain=c5ex2imp_reg_m;
run;
```

```
proc print noobs data=c5ex2imp_reg_m;
var _imputation_ age20p riagendr varname varlabel mean
stderr;
run;
```





## 输出 5.12：PROC SURVEYMEANS 输出域数据集列表

| _插补_ | age20p | RIAGENDR | VarName | VarLabel | Mean | StdErr |
|---|---|---|---|---|---|---|
| 1 | 0 | 1 | BPXPLS | 60 秒脉搏 (30 秒脉搏 * 2): | 74.996521 | 0.408191 |
| 1 | 0 | 1 | bpdxr1_1 | 将零设为缺失的舒张压 | 57.560387 | 0.935145 |
| 1 | 0 | 2 | BPXPLS | 60 秒脉搏 (30 秒脉搏 * 2): | 80.920681 | 0.473906 |
| 1 | 0 | 2 | bpdxr1_1 | 将零设为缺失的舒张压 | 58.109117 | 0.643203 |
| 1 | 1 | 1 | BPXPLS | 60 秒脉搏 (30 秒脉搏 * 2): | 70.607455 | 0.306198 |
| 1 | 1 | 1 | bpdxr1_1 | 将零设为缺失的舒张压 | 71.919643 | 0.433193 |
| 1 | 1 | 2 | BPXPLS | 60 秒脉搏 (30 秒脉搏 * 2): | 74.532855 | 0.377329 |
| 1 | 1 | 2 | bpdxr1_1 | 将零设为缺失的舒张压 | 68.819827 | 0.565795 |

输出 5.12 按 AGE20P 和 _插补_（仅适用于第一次 MI 重复）详细列出了男性和女性脉搏率及舒张压的估计均值。PROC SURVEYMEANS 为每个年龄 × 性别域生成的估计均值的标准错误正确考虑了复杂样本设计。请务必注意输出 DOMAIN 数据集中的变量名称，以便在 PROC MI ANALYZE 中稍后使用。

接下来，使用语句 ODS OUTPUT DOMAIN=c5ex2imp_reg_m 生成的输出数据集中派生的名称对 MI 数据集进行排序。此排序是 PROC MI ANALYZE 正确识别 VARNAME、AGE20P、RIAGENDR（性别）和 _插补_ 变量的每个值组合的估计均值和标准错误所必需的。

```sas
proc sort data=c5ex2imp_reg_m;
by varname age20p riagendr _imputation_;
run;
```

为完成 MI 过程，PROC MI ANALYZE 用于合并步骤 2 中新排序的输出数据集中保存的估计值。此步骤生成子群体均值估计的最终 MI 估计值、标准错误和置信区间。以下代码使用 EDF=16 选项为 NHANES 分析定义基于设计的完整自由度。再次说明，这近似为 31 个聚类 – 15 个分层 = 16 个“完整”自由度。我们还使用 BY 语句来估计男性和女性的脉搏率和舒张压的均值和方差。请注意，此 BY 语句中 VARNAME、AGE20P 和 RIAGENDR 列出的顺序对应于前面 PROC SORT 命令中的排序顺序。MODELEFFECTS 和 STDERR 语句引用步骤 2 中 PROC SURVEYMEANS 分析生成的数据集中的变量名称。

```sas
proc mianalyze data=c5ex2imp_reg_m edf=16;
   by varname age20p riagendr;
   modeleffects mean;
   stderr stderr;
   run;
```

## 输出 5.13：20 岁以上成人按性别划分的脉搏参数估计

### MIANALYZE 过程
变量名称=BPXPLS 年龄 20+ 指标=1 性别=1

| 数据集 | WORK.C5EX2IMP_REG_M |
| 插补次数 | 5 |

| 模型信息 |
|---|---|
| 数据集 | WORK.C5EX2IMP_REG_M |
| 插补次数 | 5 |

| 方差信息 |
|---|---|---|---|---|---|---|---|
| 参数 | 组间 | 组内 | 总计 | DF | 方差相对增加量 | 缺失信息比例 | 相对效率 |
| 均值 | 0.001390 | 0.004980 | 0.006918 | 14.054 | 0.017590 | 0.017412 | 0.996530 |

| 参数估计 |
|---|---|---|---|---|---|---|---|---|---|---|
| 参数 | 估计值 | 标准误 | 95% 置信限 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > |t| |
| 均值 | 70.830741 | 0.310835 | 69.96431 | 71.29718 | 14.054 | 70.608193 | 70.964325 | 0 | 227.23 | <.0001 |

### MIANALYZE 过程
变量名称=BPXPLS 年龄 20+ 指标=1 性别=2

| 数据集 | WORK.C5EX2IMP_REG_M |
| 插补次数 | 5 |

| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加量 | 缺失信息比例 | 相对效率 |
| 均值 | 0.004382 | 0.144074 | 0.150232 | 13.756 | 0.036272 | 0.035563 | 0.992932 |

| 参数 | 估计值 | 标准误 | 95% 置信限 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > |t| |
| 均值 | 74.509996 | 0.387596 | 73.67727 | 75.34296 | 13.756 | 74.407468 | 74.563896 | 0 | 192.24 | <.0001 |

## 输出 5.14：20 岁以上成人按性别划分的舒张压参数估计

### MIANALYZE 过程
变量名称=bpdxdi_1 年龄 20+ 指标=1 性别=1

| 数据集 | WORK.C5EX2IMP_REG_M |
| 插补次数 | 5 |

| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加量 | 缺失信息比例 | 相对效率 |
| 均值 | 0.009450 | 0.193398 | 0.204739 | 13.384 | 0.058638 | 0.056636 | 0.988761 |

| 参数 | 估计值 | 标准误 | 95% 置信限 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > |t| |
| 均值 | 72.077638 | 0.452481 | 71.10296 | 73.05232 | 13.384 | 71.919043 | 72.154740 | 0 | 159.29 | <.0001 |

| 数据集 | WORK.C5EX2IMP_REG_M |
| 插补次数 | 5 |

| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加量 | 缺失信息比例 | 相对效率 |
| 均值 | 0.014344 | 0.360635 | 0.375048 | 13.508 | 0.047703 | 0.044519 | 0.990782 |

| 参数 | 估计值 | 标准误 | 95% 置信限 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > |t| |
| 均值 | 68.954729 | 0.614896 | 67.34204 | 69.98741 | 13.508 | 68.496705 | 68.919627 | 0 | 111.98 | <.0001 |

输出 5.13 和 5.14 提供了感兴趣的男性和女性子群体脉搏率和舒张压的子群体均值、标准错误和 95% 置信区间的选定 MI 统计量和估计值（仅限 20 岁及以上人群）。所有统计量均考虑了复杂样本设计特征以及缺失值插补引入的变异性。结果表明，对于美国 20 岁及以上成年人，女性的估计平均脉搏率及总体均值的 95% 置信区间为 74.5 (73.7, 75.3)，男性为 70.6 (70.0, 71.3)；而男性的估计平均舒张压及 95% 置信区间为 72.1 (71.1, 73.1)，女性为 68.7 (67.3, 70.0)。

## 5.3.2 使用预测均值匹配法对具有混合协变量和单调缺失数据模式的连续变量进行插补

在本节中，第 5.3.1 节的示例被重复，使用 PROC MI 的预测均值匹配选项，而不是线性回归方法，来插补 NHANES 2009–2010 脉搏率和舒张压连续测量值的缺失值。预测均值匹配从一组相邻的观察到的“供体”值中随机选择一个值进行插补，这些供体值的回归预测值最接近缺失病例的预测值。有关预测均值匹配插补技术的回顾，请参见第 2 章，第 2.3.2 节。

请注意，在此比较示例中，只有插补步骤有所不同。在以下代码中，MONOTONE REGPMM 语句请求使用单调回归预测均值匹配方法，但其余 SAS 代码基本保持不变。如前所述，使用 PMM 方法时，无需使用 MIN、MAX 或 ROUND 语句。PROC MI 的 K 选项允许用户指定在插补缺失数据值时要考虑为“供体”的最接近观察值的数量。在此，我们使用默认值 K=5。再次说明，我们使用 WHERE 语句仅对年龄在 8 岁及以上并参与 MEC 检查的 NHANES 2009–2010 样本个体插补缺失数据。先前示例生成的复制权重、输出数据集以及 JK 系数用于 PROC SURVEYMEANS 中的 JRR 方差估计。

```sas
proc mi data=repwt_c5_ex2 nimpute=5 seed=41
out=c5ex2imp_regpmm;
where ridstatr=2 and ridageyr >= 8;
class riagendr ridrethl sdmvstra sdmvpsu;
monotone regpmm (bpxpls bpdxdi_1);
var riagendr ridrethl ridageyr sdmvstra sdmvpsu
wtmec2yr bpxpls bpdxdi_1;
run;
```

MI 步骤 2 和 3 的其余代码如下。

```sas
proc surveymeans data=c5ex2imp_regpmm varmethod=jk;
repweights repwt_1-repwt_31 / jkcoefs = .5 .5 .5 .5 .5
.5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5
.66667 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .66667 .66667
weight wtmec2yr;
by _imputation_;
domain age20p*riagendr;
var bpxpls bpdxdi_1;
ods output domain=c5ex2imp_regpmm_m;
run;
```

```sas
proc sort data=c5ex2imp_regpmm_m;
```



```
by varname age20p riagendr;
run;
ods select parameterestimates;
proc mianalyze data=cSex21mp_regpmm_m edf=16;
by varname age20p riagendr;
modeleffects mean;
stderr stderr;
run;
```

### 输出 5.15: 按性别划分的 20 岁以上成年人脉搏参数估计

| 数据集 | WORK.CSEX21MP_REGPMM_M |
|---|---|
| 插补数量 | 5 |

| 参数 | 组间 | 组内 | 总计 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| mean | 0.0022503 | 0.0021235 | 0.005138 | 13.816 | 0.032593 | 0.032047 | 0.999351 |

| 参数 | 估计值 | 标准误 | 95% 置信区间 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|
| mean | 70.561473 | 0.308445 | 66.56910 71.22386 | 13.816 | 70.454081 | 70.805219 | 0 | 228.77 | <.0001 |

### MIANALYZE 过程

变量名称=BPXPLS 20 岁以上指标=1 性别=2

| 数据集 | WORK.CSEX2XIMP_REGPMM_M |
|---|---|
| 插补数量 | 5 |

| 参数 | 组间 | 组内 | 总计 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| mean | 0.006196 | 0.130731 | 0.147169 | 13.475 | 0.052331 | 0.051751 | 0.997976 |

| 参数 | 估计值 | 标准误 | 95% 置信区间 | DF | 最小值 | 最大值 | Theta0 | 参数=Theta0 | Pr > \|t\| for H0: 参数=Theta0 |
|---|---|---|---|---|---|---|---|---|---|
| mean | 74.490677 | 0.383626 | 73.65468 75.30949 | 13.475 | 74.395920 | 74.569608 | 0 | 194.15 | <.0001 |

### 输出 5.16: 按性别划分的 20 岁以上成年人舒张压参数估计

### MIANALYZE 过程

变量名称=bpdxf1_1 20 岁以上指标=1 性别=1

| 数据集 | WORK.CSEX2XIMP_REGPMM_M |
|---|---|
| 插补数量 | 5 |

| 参数 | 组间 | 组内 | 总计 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| mean | 0.001941 | 0.196503 | 0.197812 | 14.15 | 0.011293 | 0.011228 | 0.997759 |

| 参数 | 估计值 | 标准误 | 95% 置信区间 | DF | 最小值 | 最大值 | Theta0 | 参数=Theta0 | Pr > \|t\| for H0: 参数=Theta0 |
|---|---|---|---|---|---|---|---|---|---|
| mean | 72.062077 | 0.444780 | 71.12911 73.03508 | 14.15 | 72.030043 | 72.134197 | 0 | 162.07 | <.0001 |

### MIANALYZE 过程

变量名称=bpxtx1_f 20 岁以上指标=1 性别=2

| 模型信息 |
|---|
| 数据集 | WORK.CSEX2XIMP_REGPMM_M |
| 插补数量 | 5 |

| 方差信息 |
|---|---|---|---|---|---|---|---|
| 参数 | 组间 | 组内 | 总计 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
| mean | 0.003917 | 0.340852 | 0.345103 | 14.128 | 0.012735 | 0.012653 | 0.997476 |

| 参数估计 |
|---|---|---|---|---|---|---|---|---|---|
| 参数 | 估计值 | 标准误 | 95% 置信区间 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|
| mean | 68.616639 | 0.587531 | 67.35788 69.87500 | 14.128 | 68.524345 | 68.675101 | 0 | 116.79 | <.0001 |

尽管 PMM 方法使用匹配病例的缺失值插补，但输出 5.15 和 5.16 显示的结果与 5.3.1 节中的结果相似，在该节中，单调线性回归方法通过从预测分布进行随机抽样生成了插补值。在两种不同的插补方法下，我们关于按性别和年龄划分的平均脉搏和血压率的总体结论没有改变。一般来说，我们不应期望线性回归和预测均值匹配替代方案对连续变量进行插补的分析结果之间存在显著差异。一些分析人员偏好预测均值匹配技术，因为它将插补值的抽样限制在观察值范围内（van Buuren 2012）。如上所述，这种对插补抽样的隐式“边界”可能会在从后验预测分布模拟抽样的过程中引入微小且大多可忽略的偏差。从积极方面来看，它具有鲁棒性，因为它可以防止极端抽样，这些抽样在概率分布意义上可能是“可能”的，但在现实世界中不太可能被观察到。

## 5.4 使用 FCS 方法对具有任意缺失数据模式和混合协变量的连续变量进行插补

示例 5.4.1 介绍了使用 FCS 方法对连续变量缺失数据进行插补的应用。如第 2 章所述，MCMC 和 FCS 方法使用迭代算法，旨在模拟来自联合多变量预测后验分布的抽样。MCMC 算法（Schafer 1997）是 SAS 中实现的最早的多重插补（MI）过程之一。从理论上讲，它旨在对连续变量向量中的缺失值进行插补，这些变量被假设服从多元正态分布，Y ~ MVN(μ, Σ)。PROC MI 中的 MCMC 选项具有灵活性，允许为 μ 和 Σ 使用默认的 Jeffreys（非信息性）贝叶斯先验，或为这些参数使用用户指定的替代先验。与 MCMC 类似，FCS 方法是一种迭代算法，旨在模拟多变量变量集和任意缺失数据模式的联合预测后验。但是，与 MCMC 不同，FCS 方法不对插补模型中变量联合分布的性质做出强分布假设。它可以轻松处理分类变量和连续变量的混合。FCS 方法的假设是，尽管后验分布的精确形式未知，但迭代算法将收敛到正确的预测后验，并且由 FCS 创建的插补抽样实际上将正确模拟来自正确但未知的后验分布的抽样。

本节所考虑的缺失数据问题的插补模型涉及连续变量和分类变量的混合。缺失数据模式是任意的，但插补模型中只有连续变量会出现缺失数据。插补模型中包含的分类变量是完全观察到的。尽管下面展示的示例 MI 分析可能使用 MCMC 算法执行，但在多变量插补模型中包含分类变量明显超出了 MCMC 关于 Y ~ MVN(μ, Σ) 的理论假设。Schafer (1997) 确实讨论了涉及连续变量和分类变量多变量混合的此类问题的精确贝叶斯方法。在主要软件系统中提供 FCS 类型算法之前，也常见的做法是将连续/分类变量混合视为多元正态数据进行插补。如第 2 章所述，分类变量的连续插补值随后会被“四舍五入”为整数类别值以进行最终插补。Allison (2005) 和其他人最近表明，这种做法可能存在问题，最好选择与被插补变量属性更匹配的插补方法（例如，二元变量使用逻辑回归）。尽管在以下示例中并未实际插补任何分类变量，我们仍然赞成使用 FCS 方法来解决此问题。

## 5.4.1 使用 FCS 方法对具有任意缺失数据模式和混合协变量的连续变量进行插补

示例 5.4.1 使用存储在名为 c5_ex3 的数据子集中的 NHANES 2009–2010 选定变量。与示例 5.3.1 和 5.3.2 一样，我们创建预插复制权重，合并分层和 PSU 变量，2 年 MEC 权重和 WHERE 语句包含在插补模型中，SURVEY 过程用于分析完成的数据集，并且在 PROC MIANALYZE 中指定了 EDF= 选项，以声明复杂样本方差估计的近似完全数据自由度。

本示例中包含的变量：

- MEXAM, OTHHHISP, WHITE, BLACK, OTHER: 在 DATA 步骤中创建的指标（此处未显示），基于 RIDRETH1（种族/族裔，一个没有缺失数据的分类变量）。指标变量名称为 MEXAM=墨西哥裔美国人，OTHHISP=其他西班牙裔，WHITE=非西班牙裔白人，BLACK=非西班牙裔黑人，OTHER=其他/多种族，均为编码为 1=是 0=否 的二元指标
- RIDAGEYR: 岁数，连续变量且无缺失数据，取值范围为 0–80，80+ 编码为 80 岁
- RIAGENDR: 性别，分类变量且无缺失数据，1=男性，2=女性
- WTMEC2YR: 用于分析 2 年期 MEC 数据的权重，连续变量且无缺失数据





SDMVSTRA: 复杂样本设计分层变量，分类变量，无缺失数据
SDMVPSU: 复杂样本设计 PSU 或聚类变量，分类变量，无缺失数据
SDMVSTRA_SDMVPSU: 组合复杂样本变量，分类变量，无缺失数据
RIDSTATR: 访谈状态，分类变量，无缺失数据，1=仅访谈，2=访谈和医学检查数据
IMPUTE_LBXTC: 总胆固醇插值标志变量，1=插值，0=观测值
IMPUTE_BPXSY1: 收缩压插值标志变量，1=插值，0=观测值
LBXTC: 总胆固醇 (mg/DL)，连续变量，存在部分缺失数据
BPXSY1: 收缩压测量值 1，连续变量，存在部分缺失数据

我们的分析目标是对总胆固醇进行线性回归，自变量包括收缩压的连续测量值，以及男性和墨西哥裔美国人种族的虚拟变量。分析限于 NHANES 2009–2010 受访者中在访谈时年龄为 25–35 岁并参与 MEC 检查的子群体。我们首先考察缺失数据模式和缺失数据量，将汇总限制为年龄符合资格（8 岁及以上）以提供血压和胆固醇测量值，并参与了 NHANES 健康史访谈、MEC 检查和实验室测量的受访者。

```
proc mi nimpute=0 data=c5_ex3;
   where ridstatr=2 and ridageyr >=8;
   var male mexam othhisp white black other ridageyr
   sdmvstra_sdmvpsu wtmec2yr lbxtc bpxsy1;
run;
```

## 输出 5.17：缺失数据模式网格

| 组 | 变量 | 缺失数 | ... | 模式 | ... | 组均值 ... |
|---|---|---|---|---|---|---|
| 1 | X | X | ... | X | ... | ... |
| 2 | X | X | ... | X | ... | ... |
| 3 | X | X | ... | X | ... | ... |
| 4 | X | X | ... | X | ... | ... |

输出 5.17 显示有两个变量存在缺失数据，即 LBXTC 和 BPXSY1，而所有其他变量均完全观测。此外，缺失数据模式网格显示，我们存在一种任意的缺失数据模式，包含 4 个不同的缺失数据组。每个待插值变量（LBXTC 和 BPXSY1）均为数值型连续变量。

接下来，我们创建一个名为 repwt_c5_ex3 的输出数据集，包含工作数据集中的所有变量以及多重插值步骤 2 所需的 31 个复制权重。下面的代码读取 c5_ex3 工作数据集，为 JRR 方差估计方法创建复制权重，并将复制权重存储在变量 REPWT_1 至 REPWT_31 中。

```
proc surveymeans data=c5_ex3 varmethod=jk
(outweights=repwt_c5_ex3);
strata sdmvstra; cluster sdmvpsu; weight wtmec2yr;
run ;
```

下面的 PROC MI 代码包含多个选项，包括 SEED= 选项、在 VAR 语句中使用复杂样本组合分层和聚类变量以及适当的权重、WHERE 语句、VAR 语句中按缺失程度排序的变量列表（从无缺失到缺失最多），以及用于定义分类变量的 CLASS 语句。完全条件规范（FCS）回归方法用于插值每个存在缺失数据的变量。FCS 算法的预迭代次数设置为 NBITER=10。我们请求每次迭代的回归模型详细信息（DETAILS），用于预测总胆固醇的插值模型。总胆固醇的最小值和最大值分别设置为 66 和 305，收缩压的最小值和最大值分别设置为 72 和 232。

```
proc mi data=repwt_c5_ex3 nimpute=10 seed=891
out=c5ex3_imp
min= . . . . . . . 66 72
max= . . . . . . . 305 232
round= . . . . . . . 1.0 1.0;
where ridstatr=2 and ridageyr >=8;
var male mexam othhisp white black ridageyr
sdmvstra_sdmvpsu wtmec2yr lbxtc
bpxsy1;
class sdmvstra_sdmvpsu;
fcs nbiter=10 regression (lbxtc/details) regression
(bpxsy1);
run;
```

## 输出 5.18：预测总胆固醇回归模型的 FCS 方法详细信息（部分输出）

| 插值变量 | 效应 | sdmvstra_sdmvpsu | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 插值 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LBXTC | 截距 | . | -0.010448 | -0.019843 | -0.08740 | -0.01214 | -0.009685 | -0.007758 | -0.093358 | -0.007996 | -0.021202 | -0.025061 | . |
| LBXTC | 男性 | . | -0.046258 | -0.017120 | -0.054287 | -0.056027 | -0.030106 | -0.046454 | -0.040268 | -0.081756 | -0.044139 | -0.040701 | . |
| LBXTC | 墨西哥裔美国人 | . | 0.004604 | 0.072344 | 0.085574 | 0.002178 | 0.044378 | 0.015175 | 0.046080 | 0.064166 | 0.068170 | 0.096200 | . |
| LBXTC | 其他西班牙裔 | . | 0.070682 | 0.069800 | 0.090406 | 0.065779 | 0.040851 | 0.059642 | 0.027916 | 0.091322 | 0.073819 | 0.055331 | . |
| LBXTC | 白人 | . | -0.093236 | -0.056273 | -0.048583 | -0.063208 | -0.051492 | -0.057939 | -0.086554 | -0.046337 | -0.023099 | -0.080340 | . |
| LBXTC | 黑人 | . | 0.020871 | 0.021774 | -0.020781 | -0.04333 | -0.027811 | -0.019500 | -0.035016 | 0.018220 | -0.019832 | -0.009547 | . |
| LBXTC | RIDAGEYR | . | 0.202149 | 0.239870 | 0.265996 | 0.279514 | 0.267910 | 0.273046 | 0.280287 | 0.289689 | 0.273809 | 0.273183 | . |
| LBXTC | sdmvstra_sdmvpsu | 751.0000000 | -0.13748 | -0.054747 | -0.133297 | -0.035006 | -0.138257 | -0.077382 | -0.121087 | -0.072323 | -0.130983 | -0.043387 | . |
| LBXTC | sdmvstra_sdmvpsu | 752.0000000 | -0.107053 | -0.029567 | -0.033340 | -0.080102 | -0.004128 | -0.038352 | -0.080771 | -0.014337 | -0.007934 | -0.107829 | . |
| LBXTC | sdmvstra_sdmvpsu | 761.0000000 | 0.106249 | 0.236773 | 0.317006 | 0.246573 | 0.177051 | 0.228785 | 0.167321 | 0.241532 | 0.234884 | 0.267463 | . |
| LBXTC | sdmvstra_sdmvpsu | 782.0000000 | -0.106816 | -0.089883 | -0.203980 | -0.110268 | -0.103387 | -0.220054 | -0.105468 | -0.264471 | -0.088986 | -0.191040 | . |
| LBXTC | sdmvstra_sdmvpsu | 771.0000000 | 0.108500 | 0.131000 | 0.102199 | 0.073914 | 0.038303 | 0.005133 | 0.088877 | 0.117724 | 0.007621 | 0.109500 | . |
| LBXTC | sdmvstra_sdmvpsu | 772.0000000 | 0.053801 | 0.022261 | 0.124442 | 0.032787 | 0.061958 | 0.015240 | 0.148742 | 0.028495 | 0.122008 | 0.079559 | . |

提醒：对于结果变量总胆固醇（LBXTC），DETAILS 选项请求按多重插值重复次数列出每个预测变量的参数估计值。在输出 5.19（部分输出）中，我们观察到十次多重插值重复的插值模型参数估计值非常相似，表明插值之间具有稳定性。在此输出中，请注意组合分层和 PSU 变量的不同水平，在该模型中将其视为分类变量。由于空间考虑，此处未显示完整输出。

插值后，我们按插值重复次数和年龄组考察收缩压（BPXSY1）和总胆固醇（LBXTC）的观测均值和插值均值。我们使用一个名为 AGEGP 的创建变量，跨 5 个年龄组（年龄 <=18、19-29、30-39、40-49、50+）考察观测值与插值对比。由于我们预期年龄对观测和插值血压及胆固醇的影响不同，按年龄组分析突显了这些测量值在生命历程中的变化。年龄组变量和插值指标（IMPUTE_BPXSY1 和 IMPUTE_LBXTC）已在初步数据步骤中创建（未显示）。

```
proc means data=c5ex3_imp;
class _imputation_ agegp impute_lbxtc;
var lbxtc;
run;
```

```
proc means data=c5ex3_imp;
class _imputation_ agegp impute_bpxsy1;
var bpxsy1;
run;
```

## 输出 5.19：按插值和年龄组划分的总胆固醇插值与观测均值

| 分析变量：LBXTC 总胆固醇 (mg/dL) | | | | | | | | |
|---|---|---|---|---|---|---|---|---|
| 插值编号 | 年龄分组：1: <=18, 2: 19-29, 3: 30-39, 4: 40-49, 5: 50+ | 总胆固醇插值标志 | N Obs | N | 均值 | 标准差 | 最小值 | 最大值 |
| 1 | 年龄 <=18 | 否 | 1696 | 1696 | 159.0530035 | 27.38769568 | 66.0000000 | 300.0000000 |
| | | 是 | 268 | 268 | 164.0657015 | 39.3003914 | 67.0000000 | 266.0000000 |
| | 年龄 19-29 | 否 | 1105 | 1105 | 176.2597285 | 35.9675082 | 92.0000000 | 320.0000000 |
| | | 是 | 77 | 77 | 189.1296701 | 36.3301204 | 92.0000000 | 285.0000000 |
| | 年龄 30-39 | 否 | 948 | 948 | 194.4249471 | 38.3635239 | 107.0000000 | 357.0000000 |
| | | 是 | 65 | 65 | 181.0000000 | 43.0472125 | 101.0000000 | 280.0000000 |
| | 年龄 40-49 | 否 | 1040 | 1040 | 205.2298077 | 40.0886179 | 93.0000000 | 528.0000000 |
| | | 是 | 47 | 47 | 183.0635238 | 34.4460732 | 97.0000000 | 283.0000000 |
| | 年龄 50+ | 否 | 2751 | 2751 | 198.3631407 | 42.8886263 | 90.0000000 | 380.0000000 |
| | | 是 | 188 | 188 | 200.9836917 | 41.3331307 | 111.0000000 | 304.0000000 |
| 2 | 年龄 <=18 | 否 | 1696 | 1696 | 159.0530035 | 27.38769568 | 66.0000000 | 300.0000000 |
| | | 是 | 268 | 268 | 165.8246269 | 38.9087324 | 74.0000000 | 300.0000000 |
| | 年龄 19-29 | 否 | 1105 | 1105 | 176.2597285 | 35.9675082 | 92.0000000 | 320.0000000 |
| | | 是 | 77 | 77 | 173.8701299 | 43.2423882 | 88.0000000 | 296.0000000 |
| | 年龄 30-39 | 否 | 948 | 948 | 194.4249471 | 38.3635239 | 107.0000000 | 357.0000000 |
| | | 是 | 65 | 65 | 183.8232077 | 41.8834091 | 80.0000000 | 297.0000000 |
| | 年龄 40-49 | 否 | 1040 | 1040 | 205.2298077 | 40.0886179 | 93.0000000 | 528.0000000 |
| | | 是 | 47 | 47 | 195.0000000 | 35.2173376 | 115.0000000 | 270.0000000 |
| | 年龄 50+ | 否 | 2751 | 2751 | 198.3631407 | 42.8886263 | 90.0000000 | 380.0000000 |
| | | 是 | 188 | 188 | 199.7074468 | 35.7249527 | 105.0000000 | 304.0000000 |

## 输出 5.20：按插值和年龄组划分的收缩压插值与观测均值





| 插补编号 | 年龄分组：1: <=18, 2: 19-29, 3: 30-39, 4: 40-49, 5: 50+ | 收缩压插补标志 | N Obs | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|---|
| 1 | 年龄 <=18 | 否 | 1810 | 1810 | 105.4441989 | 11.0342164 | 76.0000000 | 149.0000000 |
| | | 是 | 156 | 156 | 103.5000000 | 15.5125940 | 74.0000000 | 144.0000000 |
| | 年龄 19-29 | 否 | 1099 | 1099 | 113.0756232 | 11.4612005 | 82.0000000 | 178.0000000 |
| | | 是 | 83 | 83 | 111.7951807 | 14.3830615 | 79.0000000 | 148.0000000 |
| | 年龄 30-39 | 否 | 917 | 917 | 115.9018539 | 13.1213336 | 80.0000000 | 184.0000000 |
| | | 是 | 94 | 94 | 110.9957447 | 15.5796803 | 77.0000000 | 167.0000000 |
| | 年龄 40-49 | 否 | 989 | 989 | 119.6288947 | 15.3507433 | 82.0000000 | 190.0000000 |
| | | 是 | 98 | 98 | 122.2755102 | 15.2098230 | 73.0000000 | 165.0000000 |
| | 年龄 50+ | 否 | 2714 | 2714 | 131.9801032 | 20.2756066 | 72.0000000 | 232.0000000 |
| | | 是 | 225 | 225 | 131.8311111 | 15.7828996 | 96.0000000 | 175.0000000 |
| 2 | 年龄 <=18 | 否 | 1810 | 1810 | 106.4441989 | 11.0342164 | 76.0000000 | 149.0000000 |
| | | 是 | 156 | 156 | 106.0448718 | 14.6874284 | 77.0000000 | 146.0000000 |
| | 年龄 19-29 | 否 | 1099 | 1099 | 113.0755232 | 11.4512005 | 82.0000000 | 178.0000000 |
| | | 是 | 83 | 83 | 111.0361446 | 14.3556276 | 78.0000000 | 156.0000000 |
| | 年龄 30-39 | 否 | 917 | 917 | 115.9018539 | 13.1213336 | 80.0000000 | 184.0000000 |
| | | 是 | 94 | 94 | 114.6595745 | 15.3745728 | 74.0000000 | 149.0000000 |
| | 年龄 40-49 | 否 | 989 | 989 | 119.6288947 | 15.3507433 | 82.0000000 | 190.0000000 |
| | | 是 | 98 | 98 | 119.9693878 | 14.8327126 | 74.0000000 | 157.0000000 |
| | 年龄 50+ | 否 | 2714 | 2714 | 131.9801032 | 20.2756066 | 72.0000000 | 232.0000000 |
| | | 是 | 225 | 225 | 131.1888889 | 14.4041772 | 86.0000000 | 176.0000000 |

输出 5.19 和 5.20 展示了按年龄分组划分的总胆固醇和收缩压的插补值与观测值的估计均值，涵盖十次插补重复中的两次。结果显示，不同插补之间存在一定变异性，观测均值与插补均值之间差异较小。总体而言，当个体进入中年（40–49 岁）并步入 50 岁及以上时，总胆固醇和血压的观测均值达到最高。我们在插补均值中也观察到类似模式。此分析旨在非正式评估 FCS 插补的性能，并确保各重复及年龄组内的插补均值与这些分组内的观测均值之间没有显著差异。

值得注意的是，在 MI 步骤 2 和 3 的插补模型中使用了指示变量。在 DATA 步骤中使用指示变量对性别和种族/族裔变量进行这种直接参数化，简化了将本分析结果输入 PROC MIANALYZE 所需的后估计处理。

在下一段代码中，我们使用 PROC MI 输出的十个重复数据集，并分别使用带有 VARMETHOD=JK 选项的 PROC SURVEYREG 对每个数据集进行单独分析。使用带有 JRR 复制权重和 JK 系数选项的 REPWEIGHTS 语句，加上全样本权重 (WTMEC2YR)，以考虑复杂样本设计特征。该分析聚焦于在 25–35 岁成人亚人群中，以收缩压、是否为墨西哥裔美国人（参考组为所有其他种族/族裔）以及男性（参考组为女性）作为预测变量来回归总胆固醇。DOMAIN 语句用于我们感兴趣的亚人群，并配合 BY 语句对每个 MI 重复数据集进行分析。ODS OUTPUT 语句输出一个包含参数估计值和标准误的数据集 (c5ex3imp_regparms)。

```
proc surveyreg data=c5ex3_imp varmethod=jk;
repweights repwt_1-repwt_31 / jkcoefs=.5 .5 .5 .5 .5
.5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .66667 .66667 .66667 .5 .5
.5 .5 .5 .5 ;
weight wtmec2yr;
by _imputation;
domain age25_35;
model lbxtc = bpxsy1 mexam male / solution;
ods output parameterestimates=c5ex3imp_regparms;
run;
```

```
data c5ex3imp_regparms_1;
set c5ex3imp_regparms;
where domain eq 'Age 25-35=1';
run;
```

```
proc print;
run;
```

## 输出 5.21：来自 PROC SURVEYREG 的输出参数数据集列表（部分输出）

| 观察编号 | _插补_ | 参数 | 估计值 | 标准误 | 分母自由度 | t 值 | Pr > |t| | 域 | age25_35 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 截距 | 157.180905 | 11.6243456 | 31 | 13.52 | <.0001 | 年龄 25-35=1 | 1 |
| 2 | 1 | BPXSY1 | 0.218808 | 0.1088445 | 31 | 2.01 | 0.0532 | 年龄 25-35=1 | 1 |
| 3 | 1 | mexam | 9.094150 | 2.5821087 | 31 | 3.52 | 0.0014 | 年龄 25-35=1 | 1 |
| 4 | 1 | male | 7.914728 | 2.5913846 | 31 | 3.05 | 0.0048 | 年龄 25-35=1 | 1 |

输出 5.21 列出了由 PROC SURVEYREG 生成的输出数据集 c5ex3imp_regparms_1（仅针对第一次重复）。存储在变量 _IMPUTATION_、PARAMETER、ESTIMATE 和 STDERR 中的值将在 MI 步骤 3 中直接或间接使用。从 PROC SURVEYREG 生成的完整输出中，使用 DATA 步骤仅保存域变量等于 '年龄 25-35=1' 的记录，因为这是我们感兴趣的分析亚人群。由于我们在 PROC SURVEYREG 中正确使用了 DOMAIN 语句，因此在此处使用条件 WHERE 语句没有问题。为完成 MI 过程，我们再次使用 EDF=16 选项来指定 NHANES 2009–2010 复杂样本设计的近似完全数据自由度。

```
proc mianalyze parms=c5ex3imp_regparms_1 edf=16;
model effects intercept bpxsy1 mexam male;
run;
```

## 输出 5.22：模型和方差信息及参数估计值

| 属性 | 值 |
|---|---|
| PARMS 数据集 | WORK.C5EX3IMP_REGPARMS_1 |
| 插补次数 | 10 |

| 参数 | 组间方差 | 组内方差 | 总方差 | 自由度 | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| 截距 | 29.078537 | 106.894903 | 138.788324 | 10.344 | 0.290496 | 0.239371 | 0.979622 |
| bpxsy1 | 0.002396 | 0.009439 | 0.012042 | 10.604 | 0.275741 | 0.224155 | 0.978076 |
| mexam | 1.107892 | 7.269859 | 8.517309 | 11.935 | 0.196937 | 0.149527 | 0.985520 |
| male | 0.065861 | 6.595059 | 6.930509 | 12.441 | 0.129712 | 0.117401 | 0.988396 |

| 参数 | 估计值 | 标准误 | 95% 置信区间下限 | 95% 置信区间上限 | 自由度 | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|---|
| 截距 | 154.892708 | 11.780348 | 128.7513 | 181.0141 | 10.344 | 144.578749 | 161.571197 | 0 | 13.15 | <.0001 |
| bpxsy1 | 0.237971 | 0.100794 | -0.0083 | 0.4800 | 10.054 | 0.171935 | 0.328008 | 0 | 2.16 | 0.0643 |
| mexam | 10.008948 | 2.918442 | 4.2461 | 16.9712 | 11.935 | 0.094160 | 12.250182 | 0 | 3.64 | 0.0034 |
| male | 8.738244 | 2.511874 | 1.2988 | 12.1897 | 12.441 | 5.472085 | 7.914728 | 0 | 2.88 | 0.0194 |

输出 5.22 包含 PROC MI ANALYZE 的部分输出。模型信息表列出了 MI ANALYZE 分析中使用的数据集，并验证了使用了 M=10 次插补重复。方差信息显示收缩压变量的 FMI 最高，对墨西哥裔美国人和男性的影响较小。这是可以预期的，因为缺失数据仅出现在血压预测变量和因变量总胆固醇中。

基于 MI 回归系数估计的参数估计表，我们得出结论：在其他条件相同的情况下，收缩压每增加一个单位，对总胆固醇有正向且边缘显著（在 α=0.05 水平）的影响；而男性或墨西哥裔美国人身份会导致总胆固醇出现正向且显著的估计增加。这些 MI ANALYZE 结果将由于缺失数据插补和 NHANES 复杂样本设计而导致的估计参数增加的变异性纳入考虑。

## 5.5 总结

第 5 章介绍了用于具有单调或任意缺失数据模式的连续变量的常见插补方法。通过对标准和复杂样本设计数据集的应用，演示了 PROC MI/PROC MI ANALYZE 中的众多选项。我们还提供了应用于相同缺失数据问题的插补方法比较。





# 第6章：分类变量的多重插补

- 6.1 分类变量多重插补简介
- 6.2 使用逻辑回归法对具有单调缺失数据模式的分类变量进行插补
- 6.3 使用FCS判别函数和FCS逻辑回归法对具有任意缺失数据模式和混合协变量的分类变量进行插补
- 6.4 具有任意缺失数据模式和混合协变量的分类变量插补：FCS与MCMC/单调方法的比较
- 6.4.1 使用FCS方法对具有混合协变量和任意缺失数据模式的分类变量进行插补
- 6.4.2 使用MCMC/单调和单调逻辑方法的多步法对具有混合协变量和任意缺失数据模式的分类变量进行插补
- 6.5 总结

## 6.1 分类变量多重插补简介

本章重点介绍针对存在缺失数据的分类变量（本书中也称为“类别变量”）的多重插补方法在估计和推断方面的示例。与第5章一样，每个示例都将讲解三步MI过程，并讨论相关命令语法和输出解释。

PROC MI为分类变量缺失值的插补提供了多种方法选择。推荐的方法选择将取决于缺失数据模式和分类变量的性质。如果缺失数据模式是单调的，且插补模型仅包含分类变量或分类变量与连续变量的混合，则PROC MI单调方法是合理的选择。单调方法将使用逻辑回归对二元和有序分类变量进行缺失值插补，并使用判别函数对名义分类变量进行缺失值插补（方法回顾见第2章）。

对于任意缺失数据模式（包括包含分类变量和连续变量混合的插补模型），FCS方法通常是首选方法。FCS算法的迭代周期将分别对每个分类变量进行缺失值插补，使用与单调方法相同的技术：二元和有序变量使用逻辑回归，名义分类变量使用判别函数方法。对于缺失数据模式“近似”单调且某些变量需要插补少量缺失值以完成单调模式的情况，可以首先使用带有MONOTONE修饰符的MCMC方法来完成单调模式，然后对填充后的单调模式中的其余变量标准应用MONOTONE方法来插补缺失数据。

我们未提供使用MCMC算法和插补后舍入来对分类变量缺失值进行插补的这一已被广泛研究的做法的示例。如第2章所述，统计文献中发表的模拟研究（Allison 2005）表明，该程序在特殊情况下可能产生偏差结果（例如，应用于比例p接近0或1极端值的二元变量）。虽然该方法对某些分类变量缺失数据问题可能表现令人满意，但我们认为，单调或FCS方法中提供的逻辑或判别插补更能将插补技术与被插补变量的分类性质相匹配。

本章介绍的示例将说明这些方法（MONOTONE、FCS和MCMC/单调）在分类变量缺失数据实际问题中的应用。第6.2节说明了如何使用单调方法对单调缺失数据模式中的缺失分类响应进行插补。第6.3节接着介绍了一个涉及分类变量和连续变量的任意缺失数据问题的FCS插补示例。本章在第6.4节以FCS和MCMC/单调方法对包含分类变量缺失值的常见缺失数据问题进行比较应用作为结尾。

### 6.2 使用逻辑回归法对具有单调缺失数据模式的分类变量进行插补

分类数据的首个MI示例基于一个与心肌梗死相关的健康数据集c6_ex1，我们为示例练习对其进行了修改。原始数据集来自约翰斯·霍普金斯大学公共卫生学院的一门数据分析课程。数据和变量信息可从 http://www.biostat.jhsph.edu/~fdominic/teaching/LDA/lda.html#data 获得。该网站包含将数据读入SAS所需的原始数据和列信息。对于本示例，我们修改了数据，在变量INFARC（经历心肌梗死的二元指标）上包含缺失数据值，并创建了一个名为SELF-HEALTH的新变量，用于模拟五点有序量表（1=优秀，...,5=差）上的自我评价健康状态测量。

本示例的分析目标是估计该数据集所代表研究人群中心肌梗死的总体患病率，并估计五类自我评价健康状态变量的类别百分比。本示例涵盖多种关键技术，包括使用逻辑回归对二元和有序分类变量进行插补、在PROC MI中使用CLASS语句声明分类变量、使用PROC FREQ获取格式化为输入到PROC MIANALYZE的百分比和标准误，以及在PROC MIANALYZE中使用BY语句以获取选定BY组的统计量估计值。

### 本示例中使用的变量：

- ID：病例标识符；连续且完全观察，不用于插补
- ORAL_CON：口服避孕药使用的二元指标，完全观察
- AGE：年龄（岁），连续，完全观察
- SMOKE：受试者是否吸烟的二元指标，完全观察
- INFARC：受试者是否经历心肌梗死的二元指标，存在一些缺失数据
- SELF_HEALTH：具有值1=优秀、2=很好、3=良好、4=一般、5=差的有序分类变量，存在一些缺失数据
- IMPUTE_INFARC：INFARC的插补标志变量，1=插补值 0=观察值
- IMPUTE_SELF_HEALTH：SELF_HEALTH的插补标志变量，1=插补值 0=观察值

在进行插补之前，我们（一如既往地！）首先探索缺失数据的比率和模式。

```
proc mi nimpute=0 data=c6_ex1 simple;
run;
```

### 输出6.1：缺失数据模式

| 组 | id | oral_con | age | smoke | infarct | self_health | impute_infar | impute_self_health | 频数 | 百分比 | id | oral_con | age | smoke | infarct | self_health | impute_infar | impute_self_health | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | x | x | x | x | x | x | x | x | 190 | 50.26 | 89.30 | 20.5000 | 0.44444 | 0.48444 | 0.33222 | 2.19262 | 1.00000 | 0 | 0 |
| 2 | x | x | x | x | x | x | x | x | 4 | 1.06 | 4.30 | 89.0000 | 1.00000 | 0.77777 | 1.77333 | 3.3333 | 2.00000 | 0 | 1.000000 |
| 3 | x | x | x | x | x | x | x | x | 1 | 0.26 | 12.45000 | 2.2722 | 34.0000 | 4.0000 | 4.04648 | ... | 1.300000 | 1.000000 | |

输出6.1识别出三个不同的缺失数据组：组1有180条记录（90.0%）完全观察，组2有9条记录（4.5%）仅在INFARC上有缺失数据，组3有11条记录（5.5%）在INFARC和SELF_HEALTH上均有缺失。缺失数据模式是单调的，二元变量INFARC的缺失值百分比最高，SELF_HEALTH的缺失数据计数较少，ORAL_CON、AGE和SMOKE有完整观察。我们的多重插补模型将包含这五个变量。缺失数据模式网格中显示的几个变量不会包含在插补模型中（ID、IMPUTE_SELF_HEALTH和IMPUTE_INFARC）。回顾前几章，后两个变量是“插补标志”变量，用于后续分析中指示INFARC和SELF_HEALTH的哪些值已被插补，哪些是观察值。

以下SAS代码块使用NIMPUTE=5执行多重插补以生成五次插补重复。指定了SEED值以确保此PROC MI插补的结果在未来可以精确重复。插补数据集的五次重复将输出到SAS文件c6_ex1out。CLASS语句用于将ORAL_CON、SMOKE、INFARC和SELF_HEALTH声明为分类变量。VAR语句中指定了单调顺序，先列出所有完全观察的变量，然后按缺失数据百分比递增顺序列出SELF_HEALTH和INFARC。MONOTONE LOGISTIC语句定义了具有缺失数据的二元和有序变量INFARC和SELF_HEALTH的插补方法。DETAILS选项请求输出显示基于原始观察数据和每个完成的插补重复中SELF-HEALTH预测方程的估计逻辑回归模型参数。

```
proc mi data=c6_ex1 nimpute=5 seed=608 out=c6_ex1out;
class oral_con smoke infarct self_health;
var oral_con age smoke self_health infarct;
monotone logistic (self_health/details) logistic
(infarct);
```





run;

## 输出 6.2：来自 PROC MI 的模型信息和规范、缺失数据模式及逻辑回归模型详情

### MI 过程

| 数据集 | WORK.CO_EX1 |
| 方法 | 单调 |
| 插补次数 | 5 |
| 随机数生成器种子 | 608 |

| 方法 | 插补变量 |
| 回归 | age |
| 逻辑回归 | self_health infarc |
| 判别函数 | smoke |

| 组 | oral_con | age | smoke | self_health | infarc | 频数 | 百分比 | 组均值 age |
|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | X | X | 180 | 90.00 | 34.850000 |
| 2 | X | X | X | X | . | 9 | 4.50 | 37.777778 |
| 3 | X | X | X | . | . | 11 | 5.50 | 34.000000 |

| 插补变量 | 效应 | self_health | oral_con | smoke | 观测数据 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|---|---|---|
| self_health | 截距 | 1.000000 | . | . | -1.44246 | -1.349481 | -1.470081 | -1.202385 | -1.279440 | -1.610085 |
| self_health | 截距 | 2.000000 | . | . | -0.45874 | -0.486591 | -0.435112 | -0.323697 | -0.342802 | -0.356912 |
| self_health | 截距 | 3.000000 | . | . | 0.20273 | 0.217929 | 0.182744 | 0.125230 | 0.296288 | 0.496261 |
| self_health | 截距 | 4.000000 | . | . | 1.19830 | 1.110450 | 1.134556 | 0.907135 | 1.179838 | 1.381989 |
| self_health | oral_con | . | 0 | . | 0.02648 | -0.179208 | 0.149640 | -0.109683 | -0.086914 | -0.034715 |
| self_health | age | . | . | . | 0.01100 | -0.026386 | -0.105733 | 0.226115 | -0.007475 | -0.109410 |
| self_health | smoke | . | . | 0 | -0.01692 | 0.022631 | -0.029578 | -0.149682 | -0.105328 | -0.026459 |

输出 6.2 提供了关于插补以及用于插补自我评价健康和心肌梗塞变量缺失值的逻辑回归模型的信息。模型信息表详细说明，这两个变量均使用单调逻辑方法。由于未为 infarc 指定 DETAILS 选项，PROC MI 输出列表中仅包含用于插补 SELF_HEALTH 抽样的模型参数输出。请注意，从输出 6.2 的最后一个子表可以看出，PROC MI 使用了带有 4（即，5–1）个类别特定截距的累积 logit 模型来生成后验预测分布和插补抽样。在 SAS 中，这是逻辑回归的默认模型。默认情况下，使用编号最高的类别作为估计截距或“切分点”以及累积 logit 值的基础。对于仅具有两个类别的二元变量（如 INFARC），将使用相同形式的 logit 模型，并且编号最高的类别（例如，对于编码为 0,1 的变量，则为 1）将用作估计 logit 回归函数的基准类别。该表还列出了插补模型中其他变量将使用的默认方法（AGE 使用回归，SMOKE 使用判别函数）。但是，由于在本示例中这些变量均为完全观测变量，因此实际上并未对这些变量进行插补。

对 SELF_HEALTH 和 INFARC 进行单调插补后，我们使用 PROC TABULATE 来检查每次插补重复和插补标志值的心肌梗塞频数和百分比。

```
proc format ;
value ynf 1='Yes' 0='No' ;
value shf 1='Excellent' 2='Very Good' 3='Neutral'
4='Fair' 5='Poor' ;
run ;
```

```
proc tabulate data=c6_exlout;
class _imputation_ impute_infarc infarc;
table _imputation_ * impute_infarc='Imputed',
infarc='Infarction' *(n rowpctn='Row % ') all / rts=40;
format impute_infarc infarc ynf. ; keylabel
all='Total';
run;
```

## 输出 6.3：按插补和插补状态划分的梗塞频数列表

| 插补编号 | 已插补 | N | 行 % | N | 行 % | N |
|---|---|---|---|---|---|---|
| 1 | 否 | 141 | 78.33 | 39 | 21.67 | 180 |
| | 是 | 14 | 70.00 | 6 | 30.00 | 20 |
| 2 | 否 | 141 | 78.33 | 39 | 21.67 | 180 |
| | 是 | 17 | 85.00 | 3 | 15.00 | 20 |
| 3 | 否 | 141 | 78.33 | 39 | 21.67 | 180 |
| | 是 | 14 | 70.00 | 6 | 30.00 | 20 |
| 4 | 否 | 141 | 78.33 | 39 | 21.67 | 180 |
| | 是 | 15 | 75.00 | 5 | 25.00 | 20 |
| 5 | 否 | 141 | 78.33 | 39 | 21.67 | 180 |
| | 是 | 12 | 60.00 | 8 | 40.00 | 20 |

MI 分析的第二步涉及针对每个 MI 重复数据集估计 INFARC 和 SELF_HEALTH 变量的类别百分比和标准误。在本示例中，我们使用带有用户定义格式的 PROC FREQ 来估计两个变量各级别的百分比。使用 ODS OUTPUT ONEWAY= 生成 INFARC 和 SELF_HEALTH 的单向百分比估计输出数据集。然后，我们采用 DATA 步骤方法来计算每个变量各级别的标准误。百分比及其相关标准误均用于 PROC MIANALYZE 的处理。请注意，另一种方法是使用 TABLES 语句上的 BINOMIAL 选项，但这将需要为分类变量的每个级别使用单独的 TABLE 语句，并进行额外的数据处理以准备用于 PROC MIANALYZE 的数据集（有关详细信息，请参阅 9.4 SAS/STAT PROC FREQ 文档中的示例 40.4）。因此，我们选择在一个 DATA 步骤中直接使用简单随机抽样公式（忽略有限总体校正）se(p) ~ sqrt[p(1-p)/(n-1)] 来计算估计标准误。

```
proc freq data=c6_exlout;
    by _imputation_;
    tables infarc self_health / nofreq ;
    format infarc ynf. self_health shf.;
    ods output onewayfreqs=c6_exloutfreqs;
run;
```

```
data c6_exloutfreqs_se;
    set c6_exloutfreqs;
    stderr=sqrt(percent*(100-percent)/199) ;
run;
```

```
proc print data=c6_exloutfreqs_se;
run;
```

## 输出 6.4：自我评价健康和梗塞的百分比与标准误

| 观测值 | _Imputation_ | 表 | F_infarc | Infarc | 频数 | 百分比 | 累积频数 | 累积百分比 | F_self_health | self_health | stderr |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 表 self_health | . | . | 36 | 18.00 | 36 | 18.00 | 优秀 | 优秀 | 2.72343 |
| 2 | 2 | 表 self_health | . | . | 39 | 19.50 | 39 | 19.50 | 优秀 | 优秀 | 2.80859 |
| 3 | 3 | 表 self_health | . | . | 38 | 19.00 | 38 | 19.00 | 优秀 | 优秀 | 2.79058 |
| 4 | 4 | 表 self_health | . | . | 37 | 18.50 | 37 | 18.50 | 优秀 | 优秀 | 2.75267 |
| 5 | 5 | 表 self_health | . | . | 36 | 18.00 | 36 | 18.00 | 优秀 | 优秀 | 2.72343 |
| 6 | 1 | 表 self_health | . | . | 38 | 19.00 | 74 | 37.00 | 很好 | 很好 | 2.79058 |
| 7 | 2 | 表 self_health | . | . | 40 | 20.00 | 79 | 39.50 | 很好 | 很好 | 2.83552 |
| 8 | 3 | 表 self_health | . | . | 39 | 19.50 | 77 | 38.50 | 很好 | 很好 | 2.80859 |
| 9 | 4 | 表 self_health | . | . | 39 | 19.50 | 76 | 38.00 | 很好 | 很好 | 2.80859 |
| 10 | 5 | 表 self_health | . | . | 38 | 19.00 | 74 | 37.00 | 很好 | 很好 | 2.79058 |
| 11 | 1 | 表 self_health | . | . | 38 | 19.00 | 112 | 56.00 | 中等 | 中等 | 2.79058 |
| 12 | 2 | 表 self_health | . | . | 35 | 17.50 | 114 | 57.00 | 中等 | 中等 | 2.69352 |
| 13 | 3 | 表 self_health | . | . | 37 | 18.50 | 114 | 57.00 | 中等 | 中等 | 2.75267 |
| 14 | 4 | 表 self_health | . | . | 37 | 18.50 | 113 | 56.50 | 中等 | 中等 | 2.75267 |
| 15 | 5 | 表 self_health | . | . | 38 | 19.00 | 112 | 56.00 | 中等 | 中等 | 2.79058 |
| 16 | 1 | 表 self_health | . | . | 41 | 20.50 | 153 | 76.50 | 一般 | 一般 | 2.86178 |
| 17 | 2 | 表 self_health | . | . | 39 | 19.50 | 152 | 76.00 | 一般 | 一般 | 2.79058 |
| 18 | 3 | 表 self_health | . | . | 39 | 19.50 | 152 | 76.00 | 一般 | 一般 | 2.79058 |
| 19 | 4 | 表 self_health | . | . | 39 | 19.50 | 152 | 76.00 | 一般 | 一般 | 2.80859 |
| 20 | 5 | 表 self_health | . | . | 40 | 20.00 | 152 | 76.00 | 一般 | 一般 | 2.83552 |
| 21 | 1 | 表 self_health | . | . | 47 | 23.50 | 200 | 100.00 | 差 | 差 | 3.00565 |
| 22 | 2 | 表 self_health | . | . | 48 | 24.00 | 200 | 100.00 | 差 | 差 | 3.02751 |
| 23 | 3 | 表 self_health | . | . | 48 | 24.00 | 200 | 100.00 | 差 | 差 | 3.02751 |
| 24 | 4 | 表 self_health | . | . | 48 | 24.00 | 200 | 100.00 | 差 | 差 | 3.02751 |
| 25 | 5 | 表 self_health | . | . | 48 | 24.00 | 200 | 100.00 | 差 | 差 | 3.02751 |
| 26 | 1 | 表 infarc | 否 | 否 | 155 | 77.50 | 155 | 77.50 | | | 2.96018 |
| 27 | 2 | 表 infarc | 否 | 否 | 158 | 79.00 | 158 | 79.00 | | | 2.86733 |
| 28 | 3 | 表 infarc | 否 | 否 | 155 | 77.50 | 155 | 77.50 | | | 2.96018 |
| 29 | 4 | 表 infarc | 否 | 否 | 156 | 78.00 | 156 | 78.00 | | | 2.93561 |
| 30 | 5 | 表 infarc | 否 | 否 | 153 | 76.50 | 153 | 76.50 | | | 3.00565 |
| 31 | 1 | 表 infarc | 是 | 是 | 45 | 22.50 | 200 | 100.00 | | | 2.96018 |
| 32 | 2 | 表 infarc | 是 | 是 | 42 | 21.00 | 200 | 100.00 | | | 2.86733 |
| 33 | 3 | 表 infarc | 是 | 是 | 45 | 22.50 | 200 | 100.00 | | | 2.96018 |
| 34 | 4 | 表 infarc | 是 | 是 | 44 | 22.00 | 200 | 100.00 | | | 2.93561 |
| 35 | 5 | 表 infarc | 是 | 是 | 47 | 23.50 | 200 | 100.00 | | | 3.00668 |

输出 6.4 是来自工作数据集的列表，该数据集由对多重插补数据集进行 PROC FREQ 和 DATA 步骤处理后输出。该输出包含每次重复中 INFARC 和 SELF_HEALTH 变量各级别的估计百分比和标准误，以及 PROC FREQ 默认生成的其他变量。

最后，我们首先按 INFARC、SELF_HEALTH 对输出数据集进行排序，



and _插补_ and use PROC MIANALYZE to process c6_ex1outfreqs_se and produce MI estimated percentages and standard errors for each level of the myocardial infarction and self-rated health variables. We choose to use ODS OUTPUT to save a data set of parameter estimates, outmi_c6_ex1, and produce a compact listing of the estimated percentages and standard errors with PROC PRINT. This approach is illustrated here only as a way to save space in the output listings. The standard output produced directly from PROC MIANALYZE would also suffice.

```
proc sort data=c6_ex1outfreqs_se;
by infarc self_health _imputation_ ;
run ;

proc mianalyze data=c6_ex1outfreqs_se;
ods output parameterestimates=outmi_c6_ex1;
by infarc self_health;
modeleffects percent;
stderr stderr;
run;

proc print noobs data=outmi_c6_ex1;
var infarc self_health estimate stderr;
run;
```

### Output 6.5: Estimated Category Percentages for Myocardial Infarction and Self-Rated Health

| infarc | self_health | Estimate | StdErr |
| :--- | :--- | :--- | :--- |
| . | 优秀 | 18.800000 | 2.848953 |
| . | 很好 | 19.400000 | 2.840208 |
| . | 中等 | 18.500000 | 2.832885 |
| . | 一般 | 19.600000 | 2.902944 |
| . | 差 | 23.900000 | 3.033059 |
| 否 | . | 77.700000 | 3.113482 |
| 是 | . | 22.300000 | 3.113482 |

The PROC MIANALYZE results in Output 6.5 show that an estimated 22.3% (se=3.1%) of individuals represented by this data set experienced a myocardial infarction. Regarding self-rated health, an estimated 18.8% (2.8%) would rate their health as 优秀, 19.4% (2.8%) 很好, 18.5% (2.8%) as 中等, 19.6% (2.9%) as 一般, and 23.9% (3.0%) as 差.

## 6.3 Imputation of Classification Variables with an Arbitrary Missing Data Pattern and Mixed Covariates Using the FCS Discriminant Function and the FCS Logistic Regression Method

在本章的第二个示例中，我们演示了对具有任意缺失数据模式的分类变量进行缺失数据插补。FCS 判别函数用于插补名义变量（WKSTAT3C）的缺失数据，FCS 逻辑回归用于插补有序变量（OBESE6CA）的缺失值。本示例采用了来自全国共病调查-复制（NCS-R；Kessler 等，2004）的复杂样本设计数据。如第 4 章所述，并在之前的 NHANES 数据示例中说明，NCS-R 的复杂样本设计在三步 MI 过程中触发以下特殊操作：在插补模型和第 1 步多重插补中纳入复杂设计变量和权重；在 MI 第 2 步中使用适当的 SURVEY 过程；在使用 PROC MIANALYZE EDF= 选项时指定调整后的完整数据自由度。本示例中突出的其他功能是 PROC MI 中的 DETAILS 选项和 PROC MIANALYZE 中的 BY 语句。

Data from Part 2 of the NCS-R survey are used in this example and stored in a dataset named c6_ex2. Part 2 of the NCS-R data set (n=5,692) consists of respondents who completed NCS-R Part 1 (n=9,282) and were also selected to complete additional, more detailed questionnaire sections on various aspects of their personal mental health. See www.hcp.med.harvard.edu/ncs for more information on the structure and sections of this survey.

The analytic goal of this example is to estimate the percentage distributions of two classification variables, obesity status (OBESE6CA) and work status (WKSTAT3C), accounting for both the added variability due to the imputation of missing data and the NCS-R complex sample design effects.

### Variables used in this example:

- AGE: Age in years, continuous and fully observed
- MALE: Male, indicator variable, fully observed (1=Male, 0=Female)
- RACECAT: Race/Ethnicity, classification variable and fully observed (1=Other, 2=Hispanic, 3=Black, 4=White). We also created (not shown) a binary indicator variable for each level of Race/Ethnicity, coded as 1=Yes and 0=No. These indicator variables are OTHER, HISPANIC, BLACK, and WHITE.
- POVINDEX: Poverty Index, continuous and fully observed
- DSM_SO: Social Phobia (DSM), classification indicator of diagnosis and fully observed (1=Yes, 0=No)
- MDE: Major Depressive Episode (DSM), classification indicator of diagnosis and fully observed (1=Yes, 0=No)
- DSM_ALA: Alcohol Abuse (DSM), classification indicator of diagnosis and fully observed (1=Yes, 0=No)
- OBESE6CA: Obesity/BMI status, classification variable with some missing data (1 = BMI <=18.99, 2=19–24.99, 3=25–29.99, 4=30–34.99, 5=35–39.99, 6=40+)
- WKSTAT3C: Work Status, classification variable with some missing data (1=Employed, 2=Previously Employed, 3=Out of the labor force [OOLF])
- NCSRWTLG: NCS-R Part 2 weight, continuous, fully observed
- SESTRAT: Strata variable, classification with values from 1–42, fully observed
- SECLUSTR: Cluster variable, classification with values of 1 or 2, fully observed
- SESTRAT_SECLUSTR: Combined strata and cluster variable, classification, fully observed with 84 values, created variable for use in imputation, a concatenation of 42 strata plus values of 1 or 2 on the SECLUSTR variable

The missing data pattern in this data set is first explored using PROC MI.

```
proc mi nimpute=0 data=c6_ex2;
var age male racecat povindex ncsrwltg sestrat_seclustr
dsm_so mde dsm_ala
obese6ca wkstat3c;
run;
```

### Output 6.6: Missing Data Patterns Grid

| Pattern | Age | male | racecat | povindex | NCSRWTLG | sestrat | seclustr | DSM_ALA | OBESE6CA | WKSTAT3C | Freq | Percent |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | . | X | . | X | . | X | . | X | . | X | 891 | ... |
| 3 | . | X | . | X | . | X | . | X | . | X | 51 | ... |
| 3 | . | X | . | X | . | X | . | X | . | . | 36 | ... |

Output 6.6 presents the Missing Data Patterns Grid and details the missing data on the two classification variables of interest: obesity status (OBESE6CA) and work status (WKSTAT3C). Obesity status is an ordinal variable with 6 categories ranging from 1. BMI <= 18 or “underweight” to 6. BMI >=40 or “grossly overweight” while work status is a nominal classification variable with three categories. From the Missing Data Patterns grid, we observe 3 distinct groups: Group 1 (98.1%), which is fully observed on each variable; Group 2 (0.2%), missing only work status; and Group 3 (1.7%), with missing data on the obesity variable only. Although the overall pattern is simple, it is still considered arbitrary. Therefore, the FCS option will be used to impute the missing values for OBESE6CA and WKSTAT3C.

The SAS code below illustrates the PROC MI syntax that is used to generate M=3 imputation repetitions and create an output data set called c6_ex2_imp. The CLASS statement defines WKSTAT3C, OBESE6CA, and SESTRAT_SECLUSTR as classification variables. The FCS DISCRIM (WKSTAT3C) and LOGISTIC (OBESE6CA) syntax instructs PROC MI to use the FCS discriminant function to impute the missing values of the multinomial classification variable and work status, and the logistic regression method to impute the ordinal obesity status variable.

To illustrate an alternative to specifying race as a CLASS variable in this example, we use indicator variables for the four levels of RACECAT: White, Black, Hispanic, and Other. Three of the four indicators for race/ethnicity are specified in the VAR statement (with Hispanic as the deleted reference category). This approach is not required for the imputation but makes the declaration of covariates for the FCS DISCRIM function a bit simpler, as we can then use the indicators directly in the model specification.

By default, the DISCRIM technique in PROC MI will use only continuous variables (or those not specified in a CLASS statement) to estimate the classification function. Though the combined strata/cluster variable is treated as a classification variable in the logistic imputation model and included in our CLASS statement, we choose to omit this variable from the work status imputation model only. This exclusion is done to avoid use of a discriminant function model with a large number of classification levels used as predictors for a method that is designed primarily for



连续变量。因此，我们直接通过使用 (WKSTAT3C=) 语法指定工作状态变量（WKSTAT3C）的模型预测因子，并省略 SESTRAT_SECLUSTR 变量。请注意，在本示例中，我们强制 PROC MI 将种族/民族等类别的二元指标作为连续变量，以便在估计用于定义后验分类概率的距离函数时使用。相比之下，OBESE6CA 的逻辑回归插值模型不需要任何排除，并将使用连续变量和分类变量的标准参数化进行估计。

```
proc mi nimpute=3 data=c6_ex2 seed=987 out=c6_ex2_imp;
class wkstat3c obese6ca sestrat_seclustr;
fcs discrim(wkstat3c=age male white black other
povindex ncsrwltlg dsm_so mde
dsm_ala) logistic (obese6ca/details);
var age male white black other povindex ncsrwltlg
sestrat_seclustr dsm_so mde
dsm_ala wkstat3c obese6ca;
run;
```

## 输出 6.7：肥胖状态 FCS 插值的估计回归参数（部分输出）

| 插值变量 | 效应 | OBESE6CA | sestrat_seclustr | WKSTAT3C | 插值 1 | 插值 2 | 插值 3 |
|---|---|---|---|---|---|---|---|
| OBESE6CA | 截距 | 1.000000 | . | . | -3.518321 | -3.383443 | -3.519725 |
| OBESE6CA | 截距 | 2.000000 | . | . | -0.329332 | -0.354200 | -0.413277 |
| OBESE6CA | 截距 | 3.000000 | . | . | 1.155158 | 1.124631 | 1.003041 |
| OBESE6CA | 截距 | 4.000000 | . | . | 2.282149 | 2.253789 | 2.229130 |
| OBESE6CA | 截距 | 5.000000 | . | . | 3.251483 | 3.267530 | 3.258137 |
| OBESE6CA | AGE | . | . | . | -0.247099 | -0.266548 | -0.235976 |
| OBESE6CA | male | . | . | . | -0.193974 | -0.194558 | -0.131521 |
| OBESE6CA | white | . | . | . | 0.071522 | 0.095907 | 0.231053 |
| OBESE6CA | black | . | . | . | -0.120750 | -0.141082 | -0.022184 |
| OBESE6CA | other | . | . | . | 0.077571 | 0.063268 | 0.122774 |
| OBESE6CA | POVINDEX | . | . | . | 0.139350 | 0.105088 | 0.063899 |
| OBESE6CA | NCSRWTLG | . | . | . | 0.078217 | 0.104649 | 0.110788 |
| OBESE6CA | sestrat_seclustr | . | 11.000000 | . | 0.567077 | 0.084310 | 0.847423 |
| OBESE6CA | sestrat_seclustr | . | 12.000000 | . | 0.093297 | 0.152075 | 0.197871 |
| OBESE6CA | sestrat_seclustr | . | 21.000000 | . | -0.746318 | -0.548825 | -0.285338 |
| OBESE6CA | sestrat_seclustr | . | 22.000000 | . | 0.965340 | 0.537221 | 0.083109 |
| OBESE6CA | sestrat_seclustr | . | 31.000000 | . | 0.917327 | 1.177620 | 0.899843 |
| OBESE6CA | sestrat_seclustr | . | 32.000000 | . | -0.527405 | -0.707147 | -0.646280 |

输出 6.7 提供了 PROC MI 的部分输出，突出显示了 OBESE6CA 缺失值 FCS 逻辑回归模型插值的结果。我们请求肥胖状态插值的模型详细信息，并包含输出以评估每次插值重复的估计回归参数。

以下代码使用 PROC MI 生成的完整数据集，并使用 PROC SURVEYFREQ 执行设计调整的频数表分析。该过程用于考虑复杂样本设计并生成设计调整的标准误差。在此语法中，我们在 STRATA、CLUSTER 和 WEIGHT 语句中声明复杂样本变量和权重，并使用 TABLES 语句分析 OBESE6CA 和 WKSTAT3C，同时省略频数和总计数。像往常一样，我们通过 BY 语句请求对每次插值重复进行单独分析，并创建输出数据集 c6_ex2_freq，以供随后在 PROC MIANALYZE 中使用。最后，PROC PRINT 用于生成三次插值重复的估计百分比和标准误差的输出数据集列表。格式使用 PROC FORMAT 定义，并在 PROC PRINT 代码中应用。

```
proc surveyfreq data=c6_ex2_imp;
strata sestrat; cluster seclustr; weight ncsrwltg;
tables obese6ca wkstat3c / row nofreq nototal;
by _imputation_;
ods output oneway=c6_ex2_freq;
run;
```

```
proc format ;
value obf 1='Underweight' 2='Healthy Weight'
3='Overweight' 4='Obese Class I' 5='Obese Class II' 6='Obese Class III';
value wkf 1='Employed' 2='Unemployed' 3='OOLF';
run;
```

```
proc print data=c6_ex2_freq;
var _imputation_ obese6ca wkstat3c percent stderr;
format obese6ca obf. wkstat3c wkf. ;
run;
```

## 输出 6.8：PROC SURVEYFREQ 输出数据集列表

| 观测值 | 插值 | OBESE6CA | WKSTAT3C | 百分比 | 标准误 |
|---|---|---|---|---|---|
| 1 | 1 | 体重过轻 | . | 3.8025 | 0.3898 |
| 2 | 1 | 健康体重 | . | 37.1507 | 0.8928 |
| 3 | 1 | 超重 | . | 33.3408 | 0.7270 |
| 4 | 1 | 肥胖 I 类 | . | 15.9510 | 0.7924 |
| 5 | 1 | 肥胖 II 类 | . | 6.0784 | 0.4797 |
| 6 | 1 | 肥胖 III 类 | . | 3.6787 | 0.3929 |
| 7 | 1 | . | 已就业 | 64.7133 | 1.0082 |
| 8 | 1 | . | 失业 | 5.1326 | 0.5044 |
| 9 | 1 | . | 非劳动力 | 30.1541 | 0.9280 |
| 10 | 2 | 体重过轻 | . | 3.7216 | 0.3702 |
| 11 | 2 | 健康体重 | . | 37.4222 | 0.8769 |
| 12 | 2 | 超重 | . | 33.2007 | 0.6995 |
| 13 | 2 | 肥胖 I 类 | . | 15.9780 | 0.7791 |
| 14 | 2 | 肥胖 II 类 | . | 6.0481 | 0.4971 |
| 15 | 2 | 肥胖 III 类 | . | 3.6289 | 0.3952 |
| 16 | 2 | . | 已就业 | 64.6680 | 1.0102 |
| 17 | 2 | . | 失业 | 5.1276 | 0.5043 |
| 18 | 2 | . | 非劳动力 | 30.2084 | 0.9303 |
| 19 | 3 | 体重过轻 | . | 3.6878 | 0.3846 |
| 20 | 3 | 健康体重 | . | 37.1242 | 0.8880 |
| 21 | 3 | 超重 | . | 33.4689 | 0.8883 |
| 22 | 3 | 肥胖 I 类 | . | 15.9606 | 0.7854 |
| 23 | 3 | 肥胖 II 类 | . | 6.0515 | 0.5017 |
| 24 | 3 | 肥胖 III 类 | . | 3.7070 | 0.4005 |
| 25 | 3 | . | 已就业 | 64.8638 | 1.0292 |
| 26 | 3 | . | 失业 | 5.1047 | 0.5142 |
| 27 | 3 | . | 非劳动力 | 30.0315 | 0.9207 |

输出 6.8 提供了每个插值变量和数据集（对于 _IMPUTATION_=1,2,3）的类别百分比和 SE 估计。在此输出中，在三次 MI 重复中，我们观察到两个分类变量的每个水平的百分比和标准误差相似但略有不同。这些差异反映了用于在三次独立 MI 重复中替换缺失数据的值的随机抽取。

下一组语法首先按肥胖状态、工作状态和插值编号对 c6_ex2_freq 数据集进行排序。如前面的示例所述，此步骤是使用 PROC MIANALYZE 中的 BY 语句变量进行正确处理所必需的。PROC MIANALYZE 代码使用 EDF=42 选项来设置 NCS-R 完全自由度的正确值（84 个簇 - 42 个层 = 42 df），使用 BY 语句对两个感兴趣变量进行单独分析，并使用 ODS OUTPUT 语句创建输出参数估计和方差信息数据集。在最后一步，我们请求 PROC PRINT 列出 MIANALYZE 创建的两个输出数据集，并在输出 6.9 中呈现结果。同样，这种 ODS OUTPUT 和 PROC PRINT 方法不是必需的，但可为演示生成更紧凑的表格。

```
proc sort data=c6_ex2_freq;
by obese6ca wkstat3c _imputation_;
run;
proc mianalyze data=c6_ex2_freq edf=42;
by obese6ca wkstat3c; modeleffects percent; stderr stderr;
ods output parameterestimates=c6_ex2_mianalyze_parms
varianceinfo=c6_ex2_mianalyze_varinfo;
run;
proc print data=c6_ex2_mianalyze_varinfo; run;
proc print data=c6_ex2_mianalyze_parms; run;
```

## 输出 6.9：方差信息和参数估计

| 观测值 | OBESE6CA | WKSTAT3C | 参数 | 组间方差 | 组内方差 | 总方差 | 自由度 | 相对方差增加 | 缺失比例 | 相对效率 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | . | 已就业 | percent | 0.010666 | 1.032168 | 1.045838 | 39.444 | 0.013778 | 0.013773 | 0.995430 |
| 2 | . | 失业 | percent | 0.000221 | 0.257728 | 0.258023 | 40.086 | 0.001143 | 0.001143 | 0.999619 |
| 3 | . | 非劳动力 | percent | 0.008095 | 0.850898 | 0.858834 | 39.517 | 0.012522 | 0.012518 | 0.995646 |
| 4 | 体重过轻 | . | percent | 0.003470 | 0.140263 | 0.145260 | 38.104 | 0.032886 | 0.032831 | 0.989175 |
| 5 | 健康体重 | . | percent | 0.027214 | 0.783954 | 0.819579 | 35.959 | 0.043501 | 0.046118 | 0.964690 |
| 6 | 超重 | . | percent | 0.018000 | 0.495301 | 0.520300 | 36.784 | 0.048357 | 0.048149 | 0.964204 |
| 7 | 肥胖 I 类 | . | percent | 0.000196 | 0.617237 | 0.617448 | 40.116 | 0.000424 | 0.000424 | 0.999859 |
| 8 | 肥胖 II 类 | . | percent | 0.000276 | 0.242584 | 0.243332 | 40.071 | 0.001514 | 0.001514 | 0.999496 |
| 9 | 肥胖 III 类 | . | percent | 0.001551 | 0.159560 | 0.159508 | 39.479 | 0.013177 | 0.013172 | 0.995628 |

| 观测值 | OBESE6CA | WKSTAT3C | 参数 | 估计值 | 标准误 | 置信下限 | 置信上限 | 自由度 | 最小值 | 最大值 | Theta0 | t 值 | 概率值 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | . | 已就业 | percent | 64.747704 | 2.022932 | 62.67907 | 66.81603 | 39.444 | 64.059594 | 64.883783 | 0 | 63.30 | <.0001 |
| 2 | . | 失业 | percent | 5.121603 | 0.507960 | 4.09505 | 6.14816 | 40.086 | 5.194683 | 5.132553 | 0 | 10.08 | <.0001 |
| 3 | . | 非劳动力 | percent | 30.130669 | 0.932112 | 28.24611 | 32.01526 | 39.517 | 30.015133 | 30.209433 | 0 | 32.33 | <.0001 |
| 4 | 体重过轻 | . | percent | 3.732795 | 0.381130 | 2.95681 | 4.50878 | 38.104 | 3.687943 | 3.802495 | 0 | 9.81 | <.0001 |
| 5 | 健康体重 | . | percent | 37.232353 | 0.905627 | 35.35753 | 39.07176 | 35.959 | 37.124174 | 37.422225 | 0 | 41.12 | <.0001 |
| 6 | 超重 | . | percent | 33.336759 | 0.721318 | 31.87497 | 34.79861 | 36.784 | 33.200983 | 33.469919 | 0 | 46.22 | <.0001 |
| 7 | 肥胖 I 类 | . | percent | 15.934041 | 0.725811 | 14.37506 | 17.51414 | 40.116 | 15.910032 | 15.978598 | 0 | 20.31 | <.0001 |
| 8 | 肥胖 II 类 | . | percent | 6.053009 | 0.432327 | 5.06239 | 7.05622 | 40.071 | 6.040501 | 6.078358 | 0 | 12.28 | <.0001 |
| 9 | 肥胖 III 类 | . | percent | 3.670854 | 0.359771 | 2.89458 | 4.47713 | 39.479 | 3.628895 | 3.709575 | 0 | 9.21 | <.0001 |

方差信息表显示了使用复杂样本自由度（NCS-R 数据集中的 42），具有低 RIV 和 FMI 以及非常高的 RE 值。在此表中，BetVar 表示组间方差，WinVar 表示组内方差，TotVar 表示总方差。其他变量以类似的缩写命名。

输出 6.9 的参数估计部分包括来自 PROC MIANALYZE 的 MI 百分比和标准误差估计。这些是针对肥胖状态和工作状态变量的每个水平计算的。根据这些结果，我们看到，在插补缺失值后，估计有 41% 的 NCS-R 成年人体重过轻或正常体重，其余 59% 超重或定义为肥胖 I 类、II 类或 III 类。我们还观察到，估计有 64.7% 的成年人就业，5.1% 失业，30.1% 不在劳动力中。

MI 标准误差估计和相应的 Student t 检验均已根据插值变异性和 NCS-R 复杂


样本设计。在本示例中，我们使用类别百分比等于零的简单原假设的默认 t 检验。毫不奇怪，这些 t 检验表明，两个分析变量各水平的病例百分比与零有显著差异。此 t 检验值的原假设值可通过在 PROC MI 语句中使用 MU0= 选项更改为非简单默认值。

## 6.4 具有任意缺失数据模式和混合协变量的分类变量插补：FCS 与 MCMC/单调方法的比较

### 6.4.1 使用 FCS 方法对具有混合协变量和任意缺失数据模式的分类变量进行插补

在示例 6.4 中，我们使用选定的 NHANES 2009–2010 变量，并使用 FCS 方法对连续和分类协变量混合的分类变量进行插补。使用的数据集为 c6_ex3。

本示例中使用的 NHANES 数据集仅限于年龄在两岁及以上且完成了 MEC 检查的受访者。决定使用参与 MEC 且年龄至少为两岁的受访者，是出于不希望在插补和分析中包括婴儿的考虑。如前所述，NHANES 调查基于复杂样本设计，建议使用 SURVEY 过程和其他功能。

我们的分析目标是使用逻辑回归，将肥胖概率建模为年龄、性别、种族/族裔以及不规则脉搏率二元指标的函数。我们从第 6.4.1 节的 FCS 方法开始，然后在第 6.4.2 节中使用 MCMC/单调技术和多步插补方法重复整个分析。

本示例中使用的变量如下：

- RIDRETH1：种族/族裔，无缺失数据的分类变量，类别为 1=墨西哥裔美国人，2=其他西班牙裔，3=非西班牙裔白人，4=非西班牙裔黑人，5=其他/多种族
- RIDAGEYR：年龄（岁），无缺失数据的连续变量，取值范围为 0–80，80+ 最高编码为 80 岁
- RIAGENDR：性别，无缺失数据的分类变量，1=男性，2=女性
- WTMEC2YR：用于两年期 MEC 数据分析的权重，无缺失数据的连续变量
- SDMVSTRA：复杂样本设计分层变量，无缺失数据的分类变量
- SDMVPSU：复杂样本设计 PSU 或聚类变量，无缺失数据的分类变量
- SDMVSTRA_SDMVPSU：组合复杂样本变量，无缺失数据的分类变量
- RIDSTATR：访谈状态，无缺失数据的分类变量，1=仅访谈，2=访谈和医学检查
- IMPUTE_OBESE：指示插补值 (1) 或观测值 (0) 的分类变量
- IMPUTE_IRRPULSE：指示插补值 (1) 或观测值 (0) 的分类变量
- IRRPULSE：分类变量，具有不规则脉搏的二元指标，创建的变量且存在部分缺失数据，1=是，不规则脉搏，0=否，不规则脉搏
- OBESE：分类变量，肥胖（BMI >= 30）的二元指标，创建的变量且存在部分缺失数据，1=肥胖 0=非肥胖

以下 PROC MI 代码使用 NIMPUTE=0 选项分析此变量集的缺失数据模式。

```
proc mi nimpute=0 data=c6_ex3;
where ridstatr=2 and ridageyr >=2;
var riagendr ridreth1 ridageyr wtmec2yr
sdmvstra_sdmvpsu irrpulse obese;
run;
```

### 输出 6.10：缺失数据模式、组均值和单变量统计量

| 组 | IRRPULSE | OBESITY | RIDAGEYR | WTMEC2YR | sdmvstra_sdmvpsu | irregular | obese | 频数 | 百分比 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | x | x | x | x | x | x | x | 9008 | 99.24 |
| 2 | x | x | x | x | x | x | . | 95 | 1.00 |
| 3 | x | x | x | x | x | . | x | 245 | 0.80 |
| 4 | x | x | x | x | . | x | . | 19 | 0.10 |

| 组 | IRRPULSE | WTMEC2YR | RIDAGEYR |
|---|---|---|---|
| 1 | 1.020206 | 27002.172 | 34.822270 |
| 2 | 1.447102 | 27756.44 | 35.117838 |
| 3 | 1.886050 | 21030.034 | 37.103851 |
| 4 | 1.323330 | 12092.000 | 45.023333 |

输出 6.10 揭示了两个二元指标变量（不规则脉搏 IRRPULSE 和 肥胖 OBESE）的缺失数据。我们观察到仅不规则脉搏缺失 3.60%，仅肥胖指标缺失 1.00%，两个变量均缺失 0.16%。因此，网格指示存在两个需插补的分类变量的任意缺失数据模式。

在插补之前，将生成完整样本复制权重并存储在名为 repwgts_c6_ex3 的输出数据集中。此过程遵循第 4.5 节概述的方法，在使用复杂样本数据集且在插补过程中使用 WHERE 语句对要处理的数据记录进行子集时需要此过程。复制权重将在 MI 步骤 2 中与 jackknife 重复复制方法一起用于方差估计。

```
proc surveymeans data=c6_ex3 varmethod=jk
(outweights=repwgts_c6_ex3);
strata sdmvstra; cluster sdmvpsu; weight wtmec2yr;
run;
```

在 PROC MI 插补的第一步中，使用 FCS 逻辑回归方法对 IRRPULSE 和 OBESE 的缺失值进行插补。重复数据集输出到 c6ex3_1_imp_fcs。CLASS 语句用于将性别、种族、组合分层/PSU、不规则脉搏和肥胖声明为分类变量。FCS LOGISTIC 语句请求使用 FCS 逻辑回归模型对 IRRPULSE 和 OBESE 进行插补。VAR 语句按所需顺序列出要用于插补的变量。使用 WHERE 语句将插补子集为年龄在 2 岁及以上、接受过访谈且为 MEC 参与者的人群。

迭代 FCS 算法对插补模型中的变量进行缺失数据插补的默认顺序为 ORDER=FREQ 选项。在每次迭代中，FCS 算法将从观测值计数最高的变量开始，按顺序依次对插补模型中包含的变量进行缺失数据插补，直至观测值最少的变量。如果不使用 DETAILS 选项，默认输出仅限于模型信息和规范以及缺失数据模式网格（此处未显示）。因为我们希望评估插补过程，因此使用 PROC FREQ 按插补次数获取 IMPUTE_OBESE 和 OBESE 变量的交叉表。

```
proc mi data=repwgts_c6_ex3 nimpute=5 seed=2013
out=c6ex3_1_imp_fcs;
where ridstatr=2 and ridageyr >=2;
class riagendr ridreth1 sdmvstra sdmvpsu irrpulse
obese;
fcs logistic (obese irrpulse);
var riagendr ridreth1 ridageyr wtmec2yr
sdmvstra sdmvpsu obese irrpulse;
run;

proc freq data=c6ex3_1_imp_fcs;
by _imputation;
tables impute_obese*obese;
run;
```

### 输出 6.11：MI 重复 #1 和 #2 的插补结果

### 插补次数=1

| impute_obese | 0 | 1 | 总计 |
|---|---|---|---|
| 0 | 6893 72.39 73.24 98.77 | 2519 26.45 26.76 99.08 | 9412 98.84 |
| 1 | 86 0.90 78.18 1.23 | 24 0.25 21.82 0.94 | 110 1.16 |
| 总计 | 6979 73.29 | 2543 26.71 | 9522 100.00 |

### FREQ 过程

### 插补次数=2

| impute_obese | 0 | 1 | 总计 |
|---|---|---|---|
| 0 | 6893 72.39 73.24 98.81 | 2519 26.45 26.76 98.94 | 9412 98.84 |
| 1 | 83 0.87 75.45 1.19 | 27 0.28 24.55 1.06 | 110 1.16 |
| 总计 | 6976 73.26 | 2546 26.74 | 9522 100.00 |

输出 6.11 展示了 PROC FREQ 对 OBESE（IMPUTE_OBESE）插补标志与按插补重复次数（_IMPUTATION_）的插补 OBESE 变量进行的交叉表。输出显示了 PROC MI 生成的五次 MI 重复中前两次的交叉表结果。在每次 MI 重复中，OBESE 变量的 110 个缺失值均已插补（即 IMPUTE_OBESE=1）。检查 MI 重复 #1 的结果，观测病例中肥胖患病率由行百分比值 26.76% 表示。在同一次 MI 重复中，插补病例的相应行百分比为 21.82%。对于重复 #2，观测百分比仍为 26.76%，但插补肥胖病例显示为 24.55%。此输出未显示插补过程及结果质量方面的明显问题。

如前本书所述，在进行此类简单检查时，我们不希望插补值的分布与观测病例的分布完全一致。此类检查主要旨在检测插补模型规范或 PROC MI 命令语法中的错误。此外，如果观测值和插补值的分布存在重大差异，可能表明需要更仔细地检查并改进 PROC MI 中指定的插补模型——要么添加其他变量，要么为 PROC MI 用于绘制插补值的模型指定改进的函数形式。

在步骤 2 中，我们使用 PROC SURVEYLOGISTIC 对五个完整/插补数据集中的每一个，将肥胖概率的 logit 回归于性别、种族/族裔、年龄和不规则脉搏。带有 JK 系数选项的 REPWEIGHTS 语句和 WEIGHT 语句允许我们将完整的 NHANES 样本设计特征纳入分析。因为我们已经确定了 JK 系数的值，因此只需将相同的值插入 REPWEIGHTS 语句中（详情见第 5 章）。SURVEYLOGISTIC 语句包括 VARMETHOD=JACKKNIFE 以请求重复复制方差估计方法，而不是默认的泰勒级数线性化方法。分类变量在带有 PARAM=REFERENCE 选项的 CLASS 语句中定义，以使用参考组

参数化，当这些变量在 FCS 回归模型中用作协变量时。我们使用 ODS OUTPUT 创建参数估计的输出数据集 (c6ex3imp_fcs_est)，以供 PROC MIANALYZE 使用。在第 3 步分析之前，我们使用 PROC PRINT 检查输出数据集的内容和结构（此处仅针对第一次插值重复）。

```
proc surveylogistic data=c6ex3_1_imp_fcs varmethod=jk ;
by _imputation_ ;
repweights repwt_1-repwt_31 / jkcoefs= .5 .5 .5 .5 .5
.5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .66667 .66667 .66667 .5
.5 .5 .5 .5 .5 .5 .5 ;
weight wtmec2yr;
class riagendr ridreth1 / param=reference ;
model obese = (event='1') riagendr ridreth1 ridageyr
irrpulse ;
format ridreth1 racef. riagendr sexf. ;
ods output parameterestimates=c6ex3imp_fcs_est ;
run;
```

```
proc print data=c6ex3imp_fcs_est ;
run ;
```

### 输出 6.12：来自 PROC SURVEYLOGISTIC 的参数估计输出数据集的部分列表

| 观测数 | _Imputation_ | 变量 | 类别值 0 | 自由度 | 估计值 | 标准误 | Wald 卡方 | 卡方概率 |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 截距 | | 1 | -2.7695 | 0.1514 | 334.4881 | <.0001 |
| 2 | 1 | RIAGENDR | 1=男 | 1 | -0.0190 | 0.0886 | 0.0482 | 0.8282 |
| 3 | 1 | RIDRETH1 | 1=墨西哥裔美国人 | 1 | 0.9526 | 0.1735 | 30.1805 | <.0001 |
| 4 | 1 | RIDRETH1 | 2=其他西班牙裔 | 1 | 0.7706 | 0.1661 | 22.0328 | <.0001 |
| 5 | 1 | RIDRETH1 | 3=非西班牙裔白人 | 1 | 0.6267 | 0.1337 | 21.9582 | <.0001 |
| 6 | 1 | RIDRETH1 | 4=非西班牙裔黑人 | 1 | 1.3124 | 0.1775 | 54.6549 | <.0001 |
| 7 | 1 | RIDAGEYR | | 1 | 0.0283 | 0.00124 | 522.4675 | <.0001 |
| 8 | 1 | irrpulse | | 1 | -0.4006 | 0.2348 | 3.0491 | 0.0808 |

输出 6.12 包含用于 PROC MIANALYZE 的输出数据集的第一次插值重复的打印结果。除了提供逻辑回归参数及其标准误的 MI 重复估计外，此 PROC PRINT 输出还显示了来自 PROC SURVEYLOGISTIC 的输出数据集的结构（包括变量名），该结构作为 PROC MIANALYZE 估计和推断步骤的输入。

MI 第 3 步使用 PROC MIANALYZE 合并前一次 PROC SURVEYLOGISTIC 分析的重复结果。以下代码使用 PARMS(CLASSVAR=CLASSVAL) 语句将输入数据集声明为参数类型，其中类变量 CLASSVAL0 包含性别和种族变量的水平。（提醒：PROC MIANALYZE 接受多种数据集类型，如 PARMS、DATA、COVB 等；有关详细信息，请参见第 8 章和 SAS/STAT PROC MIANALYZE 文档。）我们还在 PROC 语句中使用 EDF=16 选项，将完全数据自由度设置为 16，以考虑 NHANES 数据集的复杂样本设计。

性别和种族/族裔在 CLASS 语句中声明为分类变量。不规则脉搏被编码为二进制指标，1=是，0=否，可以直接在 MODELEFFECTS 语句中使用，无需将其声明为 CLASS 变量。

```
proc mianalyze parms(classvar=classval)=c6ex3imp_fcs_est
edf=16;
class riagendr ridreth1;
modeleffects intercept riagendr ridreth1 ridageyr
irrpulse;
run;
```

### 输出 6.13：来自 PROC MIANALYZE 的模型信息、方差信息和参数估计

| MIANALYZE 过程 | | | | | | | | | |
| 模型信息 | | | | | | | | | |
| PARMS 数据集 | WORK.C6EX3IMP_FCS_EST | | | | | | | | |
| 插值次数 | 5 | | | | | | | | |
| 方差信息 | | | | | | | | | |
| 参数 | riagendr | ridreth1 | 组间 | 组内 | 总计 | 自由度 | 方差相对增加 | 缺失信息比例 | 相对效率 |
| 截距 | | | 0.000232 | 0.022871 | 0.023150 | 14.130 | 0.012100 | 0.012105 | 0.997858 |
| riagendr | 1=男 | | 0.00008895 | 0.007796 | 0.007806 | 14.269 | 0.001365 | 0.001364 | 0.999727 |
| ridreth1 | | 1=墨西哥裔美国人 | 0.00073967 | 0.036041 | 0.036930 | 14.273 | 0.002569 | 0.002564 | 0.999410 |
| ridreth1 | | 2=其他西班牙裔 | 0.000102 | 0.027871 | 0.027992 | 14.253 | 0.004372 | 0.004363 | 0.999128 |
| ridreth1 | | 3=非西班牙裔白人 | 0.00054499 | 0.018952 | 0.019816 | 14.284 | 0.003581 | 0.003545 | 0.996292 |
| ridreth1 | | 4=非西班牙裔黑人 | 0.00010925 | 0.031220 | 0.031233 | 14.31 | 0.000420 | 0.000420 | 0.999918 |
| ridageyr | | | 4.496548E-6 | 0.000001469 | 0.000001563 | 13.781 | 0.035994 | 0.035319 | 0.992696 |
| irrpulse | | | 0.00120150 | 0.058114 | 0.059792 | 13.879 | 0.028969 | 0.028273 | 0.994377 |

| 参数 | riagendr | ridreth1 | 估计值 | 标准误 | 95% 置信区间 | | 自由度 | 最小值 | 最大值 | Theta0 | 参数=Theta0 | Pr > |t| |
| 截距 | | | -2.768373 | 0.162151 | -3.09241 | -2.44034 | 14.138 | -2.783901 | -2.742341 | 0 | -18.18 | <.0001 |
| riagendr | 1=男 | | -0.021146 | 0.083393 | -0.21028 | 0.16798 | 14.206 | -0.025947 | -0.010342 | 0 | -0.24 | 0.8142 |
| ridreth1 | | 1=墨西哥裔美国人 | 0.643018 | 0.173002 | 0.27293 | 1.31340 | 14.273 | 0.61247 | 0.682565 | 0 | 6.45 | <.0001 |
| ridreth1 | | 2=其他西班牙裔 | 0.775661 | 0.167310 | 0.41721 | 1.13371 | 14.253 | 0.761031 | 0.788676 | 0 | 4.63 | 0.0004 |
| ridreth1 | | 3=非西班牙裔白人 | 0.620718 | 0.130449 | 0.33487 | 0.91886 | 14.284 | 0.613965 | 0.622149 | 0 | 4.50 | 0.0004 |
| ridreth1 | | 4=非西班牙裔黑人 | 1.311176 | 0.176728 | 0.92900 | 1.69945 | 14.31 | 1.300057 | 1.314412 | 0 | 7.42 | <.0001 |
| ridageyr | | | 0.023843 | 0.001246 | 0.02087 | 0.03103 | 13.781 | 0.023929 | 0.023859 | 0 | 22.75 | <.0001 |
| irrpulse | | | -0.372211 | 0.244504 | -0.89705 | 0.15269 | 13.879 | -0.409609 | -0.330273 | 0 | -1.52 | 0.1504 |

输出 6.13 包含来自 PROC MIANALYZE 的模型和方差信息以及参数估计表。我们观察到，方差相对增加统计量均相当低，相对效率均接近 1.0，表明由于缺失信息导致的方差增加很小，插值重复次数足以实现良好的效率（相对于无限次重复的最大值 1.0）。参数估计和标准误正确考虑了 NHANES 调查的复杂样本设计以及 MI 过程中的插值变异性。

基于参数估计结果，我们得出结论：在调整模型中其他因素后，男性肥胖的估计 log-odds 并不显著低于女性。与其他种族/族裔类别相比，墨西哥裔美国人、其他西班牙裔、白人和黑人均具有显著升高的肥胖 log-odds。此外，肥胖随年龄增长而增加，但不规则脉搏与肥胖状态无显著关联。请注意，假设 H0: βj=0 的 Student t 检验的自由度。相对较小（与 n-1 相比）且非整数的值是由于我们指定了 NHANES 复杂样本设计的近似完全自由度（EDF=16）以及 PROC MIANALYZE 默认使用 Barnard-Rubin 公式来计算基于插值数据的 MI 推断的自由度所致。

## 6.4.2 使用 MCMC/单调和单调逻辑方法的多步法对具有混合协变量和任意缺失数据模式的分类变量进行插值

第 6.4.2 节介绍了第 6.4.1 节中使用的 FCS 方法的替代方案。在本节中，我们重复了上一节的示例，但使用了带有 MCMC 单调和单调 LOGISTIC 方法的多步插值方法。所述多步方法首先采用 MCMC 单调方法插入足够的缺失数据，以生成插值模型中变量的单调缺失数据，然后使用单调 LOGISTIC 回归技术完成插值。

从历史上看，此方法在实践中常被用于对具有任意缺失数据模式的分类变量进行插值，尤其是在 FCS 方法不可用或不可行的情况下。在此，我们演示了两步法，并展示最终参数和标准误估计，以与第 6.4.1 节的基于 FCS 的结果进行一般比较。

回顾输出 6.10，缺失数据模式是任意的，并且有四组不同的病例：1. 完全观察到的病例（95.24%）；2. 仅缺失 OBESE 的病例（1.00%）；3. 仅缺失 IRRPULSE 的病例（3.60%）；以及 4. 同时缺失 OBESE 和 IRRPULSE 的病例（0.16%）。另外，请注意，根据输出 6.10，如果我们能够首先插入仅 OBESE 变量有缺失数据的 95 个病例的缺失值，则缺失数据问题将被“转换”为单调


pattern.

在第一次插补步骴中，我们使用MCMC方法及可选的IMPUTE=MONOTONE语句，仅插补足够的缺失数据以生成单调缺失数据模式。此外，我们使用ROUND、MIN和MAX选项，以确保插补值落在由观测值定义的现实范围内；使用WHERE语句选择年龄两岁或以上并完成MEC访谈的NHANES受访者；使用VAR语句仅在插补中使用选定的变量。使用ROUND语句是因为MCMC方法假设所有变量均为连续变量，并且存在插补超出现实范围（如由MIN/MAX值的范围定义）的极端值的可能性。ROUND、MIN和MAX选项通过将插补值控制为整数，且最小值和最大值分别为0和1，来解决此问题。插补模型中包含但无缺失数据的变量，在ROUND、MIN和MAX选项中被赋值为‘.’，隐含列表对应VAR语句中指定的顺序。

```
proc mi data=repwgts_c6_ex3 nimpute=5 seed=2013
out=c6ex3_2_imp_1ststep
round= . . . . 1 1
min= . . . . 0 0
max= . . . . 1 1;
where ridstatr=2 and ridageyr >= 2;
mcmc impute=monotone;
var riagendr ridreth1 ridageyr wtmec2yr
sdmvstra_sdmvpsu obese irrpulse;
run;
```

请注意，此处我们允许有限地使用MCMC算法，为二元变量OBESE插补少量缺失数据。如前几章所述，我们不建议使用MCMC对分类型变量进行大规模插补。

## 输出6.14：OBESE变量首次MCMC单调插补的模型信息和缺失数据模式

| 特征 | 值 |
| :--- | :--- |
| 数据集 | WORKING.BIG |
| 方法 | 单调数据MCMC |
| 多重插补链 | 单链 |
| MCMC初始估计 | EM后验众值 |
| 起始 | 起始值 |
| 先验 | Jeffreys |
| 插补次数 | 5 |
| 烧入迭代次数 | 200 |
| 迭代次数 | 100 |
| 随机数生成器种子 | 2013 |

| 组 | RIAGENDR | RIDRETH1 | RIDAGEYR | WTMEC2YR | smokever | smoknow | obese | 插补 | 迭代 | 百分比 | RIAGENDR | RIDRETH1 | RIDAGEYR | WTMEC2YR | smokever | smoknow | obese | 迭代次数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | X | X | X | X | X | X | X | X | X | 8089 | 95.4 | 1.000000 | 2.76012 | 27482270 | 26600 | 114.000002 | 0.000000 | 1.000000 |
| 2 | X | X | X | X | X | X | X | X | X | 340 | 3.80 | 1.000000 | 2.005506 | 37.700001 | 20000 | 811.440000 | 2.015146 | |
| 3 | X | X | X | X | X | X | X | X | X | 96 | 1.00 | 1.440106 | 2.779048 | 38.170000 | 23404 | 809.000000 | 0.000000 | |
| 4 | X | X | X | X | X | X | X | O | O | 16 | 0.16 | 1.532320 | 2.000000 | 40.552333 | 26000 | 100.000000 | | |

输出6.14包含模型信息和反映首次插补详情的缺失数据模式网格。在模型信息表中，我们观察到使用单一MCMC链创建了5次插补重复，包含200次烧入迭代和每次插补100次迭代。MCMC链中估计的初始起始值基于EM后验众值。

缺失数据模式表中，每个变量都有一系列‘X’、‘.’或‘O’条目，其中X表示观测数据，‘.’表示在此MCMC单调步骴中被插补的缺失数据，‘O’表示在此步骴中未被插补的缺失数据。我们注意到，肥胖状态变量上有缺失数据的95条记录被插补，从而生成单调模式。由于此插补仅插补足够的数据以创建所需的单调模式，因此未生成方差信息或参数估计表等其他输出。

接下来，我们插补剩余的缺失数据。鉴于已有五次MI重复，我们对初始MCMC单调步骴生成的每次MI重复仅执行一次第二步插补，以填充c6ex3_2_imp_1ststep数据集中任何剩余的缺失数据。为确保完整性，使用BY语句以确保插补#1的插补变异性被纳入此次第二次插补。

在第二次插补步骴中，指定使用单调LOGISTIC方法，这是插补二元分类变量OBESE和IRRPULSE的首选方法。在此单调插补步骴中，PROC MI创建一个包含最终重复的输出数据集，名为c6ex3_2_imp_2ndstep，供后续MI步骴2和3使用。

```
proc mi data=c6ex3_2_imp_1ststep nimpute=1 seed=2013
out=c6ex3_2_imp_2ndstep;
where ridstatr=2 and ridageyr >=2;
by _imputation_;
class riagendr ridreth1 sdmvstra sdmvpsu irrpulse
obese;
var riagendr ridreth1 ridageyr wtmec2yr
sdmvstra_sdmvpsu obese irrpulse;
monotone logistic (obese/details) logistic
(irrpulse/details);
run;
```

## 输出6.15：第二次插补的模型信息和缺失数据模式

| | |
|---|---|
| 数据集 | WORK.C6EX3_2_IMP_1STSTEP |
| 方法 | 单调 |
| 插补次数 | 1 |
| 随机数生成器种子 | 1552526718 |

| 方法 | 插补变量 |
|---|---|
| 回归 | RIDAGEYR WTMEC2YR |
| 逻辑回归 | obese irrpulse |
| 判别函数 | sdmvstra_sdmvpsu |

| 组 | RIAGENDR | RIDRETH1 | RIDAGEYR | WTMEC2YR | sdmvstra_sdmvpsu | obese | irrpulse | 频数 | 百分比 | RIDAGEYR | WTMEC2YR |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | X | X | X | X | 9164 | 96.24 | 34.930604 | 30822 |
| 2 | X | X | X | X | X | X | . | 349 | 3.80 | 37.320631 | 30204 |
| 3 | X | X | X | X | X | . | . | 15 | 0.16 | 46.533333 | 30598 |

输出6.15详细说明了缺失数据模式为单调，并列出了两个分类变量剩余待插补的记录数。上述输出仅针对五个插补数据集中的一个（重复#5），但该模式适用于每个单独的重复。在此次第二次插补步骴中，我们在不规则脉搏变量上总共插补了5*343=1715个缺失数据值，并在肥胖状态和不规则脉搏上各插补了5*15=75个缺失数据值。

多步骴插补完成后，我们展示了重复的PROC SURVEYLOGISTIC分析代码（结果未在此显示），随后是PROC MIANALYZE命令，用于合并MI过程步骴1和2的结果。请注意，在此次分析中，我们使用在插补前创建的复制权重，并在PROC SURVEYLOGISTIC中使用JKCOEFS选项和Jackknife重复复制方差估计方法。

```
proc surveylogistic data=c6ex3_2_imp_2ndstep
varmethod=jk;
repweights repwt_1-repwt_31 / jkcoefs= .5 .5 .5 .5 .5
.5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .66667 .66667 .66667
.5 .5 .5 .5 .5 .5;
weight wtmec2yr;
by _imputation_;
class riagendr ridreth1 / param=reference;
model obese (event='1')=riagendr ridreth1 ridageyr
irrpulse;
format ridreth1 racef. riagendr sexf.;
ods output parameterestimates=c6ex3imp_2steps_est;
run;

proc mianalyze
parms(classvar=classval)=c6ex3imp_2steps_est edf=16;
class riagendr ridreth1;
modeleffects intercept riagendr ridreth1 ridageyr
irrpulse;
run ;
```

## 输出6.16：基于多步骤插补的PROC MIANALYZE模型信息、方差信息和参数估计

| 参数 | rngseed | ridreth1 | 组间 | 组内 | 总计 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | | | 0.000043196 | 0.022423 | 0.022467 | 14.283 | 0.002011 | 0.002009 | 0.999659 |
| riagendr | 1=男性 | | 0.000011182 | 0.007725 | 0.007739 | 14.291 | 0.001737 | 0.001735 | 0.999953 |
| ridreth1 | 1=墨西哥裔美国人 | | 0.000021002 | 0.026885 | 0.026909 | 14.304 | 0.000843 | 0.000843 | 0.999931 |
| ridreth1 | 2=其他西班牙裔 | | 0.000003388 | 0.027956 | 0.027967 | 14.273 | 0.000376 | 0.000371 | 0.999960 |
| ridreth1 | 3=非西班牙裔白人 | | 0.000059613 | 0.018534 | 0.018602 | 14.263 | 0.003678 | 0.003672 | 0.999963 |
| ridreth1 | 4=非西班牙裔黑人 | | 0.000008797 | 0.031333 | 0.031344 | 14.311 | 0.000337 | 0.000337 | 0.999993 |
| ridageyr | | | 2.6859744E-6 | 0.000001517 | 0.000001550 | 13.867 | 0.021242 | 0.021012 | 0.999915 |
| irrpulse | | | 0.00020634 | 0.051120 | 0.054629 | 13.501 | 0.051705 | 0.050310 | 0.990038 |

| 参数 | rngseed | ridreth1 | 估计值 | 标准误 | 95%置信区间 | DF | 最小值 | 最大值 | Theta0 | 参数=H0，对H0: 参数=Theta0 | Pr > |t| |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | | | -2.771799 | 0.149918 | -3.06273 -2.45086 | 14.263 | -2.760873 | -2.762503 | 0 | -18.49 | <.0001 |
| riagendr | 1=男性 | | -0.021655 | 0.057999 | -0.23067 0.18767 | 14.291 | -0.023659 | -0.017094 | 0 | -0.25 | 0.8090 |
| ridreth1 | 1=墨西哥裔美国人 | | 0.945020 | 0.172949 | 0.57833 1.31187 | 14.304 | 0.943074 | 0.950524 | 0 | 5.46 | <.0001 |
| ridreth1 | 2=其他西班牙裔 | | 0.782431 | 0.190335 | 0.42932 1.13555 | 14.273 | 0.773812 | 0.794657 | 0 | 4.70 | 0.0003 |
| ridreth1 | 3=非西班牙裔白人 | | 0.632062 | 0.130358 | 0.34004 0.92409 | 14.263 | 0.615264 | 0.637875 | 0 | 4.93 | 0.0004 |
| ridreth1 | 4=非西班牙裔黑人 | | 1.313490 | 0.177042 | 0.93451 1.69242 | 14.311 | 1.302497 | 1.317433 | 0 | 7.42 | <.0001 |
| ridageyr | | | 0.020408 | 0.001245 | 0.02074 0.03100 | 13.967 | 0.020142 | 0.020854 | 0 | 22.82 | <.0001 |
| irrpulse | | | -0.306340 | 0.253563 | -0.83065 0.15837 | 13.501 | -0.477056 | -0.340963 | 0 | -1.54 | 0.1468 |

将MCMC/单调多步骴方法（输出6.16）的参数估计和t检验与基于FCS插补方法（输出6.13）的相同统计量进行比较，发现预测肥胖概率的最终逻辑模型的估计参数存在细微差异。然而，差异非常小，以至于两种方法都将导致关于肥胖与预测因素（年龄、性别、种族/族裔和不规则脉搏率）关系的相同推断。

这些结果表明，FCS或多步骴方法都是对具有任意缺失数据模式的NHANES分类变量进行插补的良好选择。不过，一般而言，FCS和MCMC/单调方法的可比性将取决于插补模型中包含的变量以及缺失数据的比率和特定任意模式。鉴于其灵活性和易用性，我们的



对于此类大多数问题，个人偏好是使用 FCS 方法对具有任意缺失数据模式的分类变量进行插补。

## 6.5 摘要

本章提供了具有单调和任意缺失数据模式以及连续和分类协变量混合的分类变量插补示例。同时使用了标准和复杂样本设计数据集，并考虑了正确的插补方法、用于分析插补数据集的标准和 SURVEY 过程以及 PROC MI 和 PROC MIANALYZE 的许多可选功能。

# 第 7 章：多重插补案例研究

## 7.1 多重插补案例研究

### 7.2 使用完整病例分析和缺失数据多重插补对 HRS 2006 数据进行比较分析

### 7.2.1 缺失数据探索

### 7.2.2 使用 PROC SURVEYLOGISTIC 进行完整病例分析

### 7.2.3 使用带有诊断迹线图的 FCS 方法对具有任意缺失数据模式的缺失数据进行多重插补

### 7.2.4 使用 PROC SURVEYLOGISTIC 对插补数据集进行逻辑回归分析

### 7.2.5 将 PROC MI ANALYZE 与逻辑回归输出结合使用

### 7.2.6 完整病例分析与多重插补分析的比较

### 7.3 纵向癫痫发作数据的插补与分析

### 7.3.1 癫痫发作数据简介

### 7.3.2 癫痫发作数据探索性分析

### 7.3.3 多条记录转单条记录数据

### 7.3.4 缺失数据多重插补

### 7.3.5 转换回多条记录数据以分析插补数据集

### 7.3.6 插补数据集的回归分析

### 7.4 摘要

### 7.1 多重插补案例研究

第 7 章介绍了两个典型的“现实世界”数据分析项目案例研究。示例中使用了 2006 年健康与退休研究（HRS；可于 http://hrsonline.isr.umich.edu/ 获取）的数据以及从约翰斯·霍普金斯大学下载的纵向癫痫发作次数数据集（可于 http://www.biostat.jhsph.edu/~fdominic/teaching/LDA/lda.html 获取；Thall and Vail [1990]）。

### 7.2 使用完整病例分析和缺失数据多重插补对 HRS 2006 数据进行比较分析

第一个案例研究基于 2006 年 HRS 的数据。HRS 是一项纵向小组研究，每 2 年调查一次 50 岁以上的美国代表性样本。尽管 HRS 从设计上是一项纵向调查，但我们仅使用 2006 年数据收集波的数据，并将分析视为时间上的横截面，而非纵向（随时间变化）。

我们的分析示例侧重于糖尿病诊断与 HRS 访谈中收集的一系列社会人口学和健康措施之间的关联。分析仅限于年龄在 50 岁或以上且权重非零的受访者。50 岁以上和非零权重限制排除了少数非样本、在疗养院或年龄小于 HRS 研究感兴趣年龄组的病例（详情请参阅 HRS 文档）。由于 HRS 数据集 c7_ex1 基于复杂样本设计，因此需要使用 SURVEY 过程（Heeringa, West, and Berglund 2010）。在本示例中，我们比较了分析中处理缺失数据的两种方法：1）完整病例分析——仅使用所有变量均无缺失值的病例——以及 2）多重插补估计和推断方法。

本示例中使用的变量包括：

- STRATUM_SECU：合并分层和 SECU 变量，表示复杂样本设计的分类变量，无缺失数据
- KWGTR：2006 年 HRS 受访者权重，无缺失数据的连续变量，范围为 930–16,532
- KAGE：2006 年年龄（岁），无缺失数据的连续变量，范围为 50–105
- GENDER：性别，编码为 1=男性，2=女性的分类变量，无缺失数据
- RACECAT：种族/族裔，编码为 1=西班牙裔，2=白人，3=黑人，4=其他的分类变量，部分缺失数据
- EDCAT：教育程度，编码为 1=0–11，2=12，3=13–15，4=16+ 的分类变量，部分缺失数据
- DIABETES：是否患有糖尿病的指示变量，编码为 0=否，1=是，部分缺失数据
- ARTHRITIS：是否患有关节炎的指示变量，编码为 0=否，1=是，部分缺失数据
- BODYWGT：体重（磅），连续变量，部分缺失数据，范围为 73–400 磅
- SELFHEALTH：自我评价健康状况，编码为 1=优秀，2=很好，3=良好，4=一般，5=差的分类变量，部分缺失数据

我们的分析计划包括应用逻辑回归模型来研究糖尿病诊断与 HRS 受访者性别、种族、自我评价健康状况和体重之间的关联。在整个三步 MI 过程中，我们考虑复杂样本设计效应。此外，我们将 MI 逻辑回归分析的结果与完整病例分析获得的结果进行比较，后者排除一个或多个变量存在缺失值的病例。

### 7.2.1 缺失数据探索

第一步是通过使用带有 NIMPUTE=0 选项的 PROC MI 来检查缺失数据模式和单变量统计量。

```
proc mi nimpute=0 data=c7_ex1;
run;
```

### 输出 7.1：2006 年 HRS 数据集的缺失数据模式和组均值

| 组 | MIMPUTE | AGEM_THNK | 性别 | RACECAT | MARSTAT | DIABETES | ARTHRITIS | SMOKSTAT | SELFHEALTH | BODYWGT | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | x | x | x | x | x | x | x | x | x | x | ... |
| 2 | x | x | x | x | x | x | x | x | x | x | ... |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 14 | x | x | x | x | x | x | x | x | x | x | ... |

输出 7.1 显示了任意缺失数据模式，EDUCAT、RACECAT、DIABETES、ARTHRITIS、SELFHEALTH 和 BODYWGT 变量上的缺失数据量各不相同。待插补的变量包括混合变量类型，体重（BODYWGT）为连续变量，而其他变量为分类（类别）变量。缺失数据模式网格中表示了 14 个不同的组。各个变量的缺失数据百分比范围为 0.01% 至 1.39%。完全观测数据的记录数为 16,592 条，占 97.86%。

### 7.2.2 使用 PROC SURVEYLOGISTIC 进行完整病例分析

在插补之前，我们使用逻辑回归进行完整病例分析，将糖尿病这一二元结局变量回归于种族、性别、自我评价健康状况和体重。在此，对缺失数据不做任何处理。

在以下代码中，使用 PROC SURVEYLOGISTIC 可正确考虑 HRS 复杂样本设计和 2006 年的个体权重。尽管这正确处理了复杂样本设计和权重，但任何存在缺失数据的病例都将从分析中排除。以下 SURVEYLOGISTIC 输出表明，我们的工作病例数为 16,679 例（16,954–275 例模型中包含的变量存在缺失数据 =16,679）。

读取的观测数 16954
使用的观测数 16679
注意：由于响应变量或解释变量存在缺失值，删除了 275 个观测值。

我们在模型语句中使用 DIABETES (EVENT='1') 来建模患糖尿病的概率，并结合使用 STRATA、CLUSTER、WEIGHT 和 CLASS 语句来设计调整后的逻辑回归。CLASS 语句中请求的变量使用参考组而非效应编码参数化（PARAM=REF）。使用的协变量为性别、种族、自我评价健康状况和体重。

```
proc surveylogistic data=c7_ex1;
weight kwgtr; strata stratum; cluster secu;
class racecat gender selfhealth / param=ref;
model diabetes (event='1')=gender racecat selfhealth bodywgt;
run;
```

### 输出 7.2：糖尿病逻辑回归模型——完整病例分析（年龄 50 岁及以上的 HRS 受访者）

| 参数 | | 自由度 | 估计值 | 标准误 | Wald 卡方值 | Pr > Chi Sq |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | | 1 | -2.2443 | 0.2011 | 124.5321 | <.0001 |
| 性别 | 1 | 1 | -0.1348 | 0.0579 | 5.4282 | 0.0198 |
| 种族/族裔 | 1 | 1 | -0.1313 | 0.1488 | 0.7787 | 0.3775 |
| 种族/族裔 | 2 | 1 | -0.6133 | 0.1347 | 20.7445 | <.0001 |
| 种族/族裔 | 3 | 1 | -0.1629 | 0.1542 | 1.1161 | 0.2908 |
| 自我评价健康状况 | 1 | 1 | -2.2541 | 0.1312 | 295.2350 | <.0001 |
| 自我评价健康状况 | 2 | 1 | -1.5216 | 0.1043 | 212.9046 | <.0001 |
| 自我评价健康状况 | 3 | 1 | -0.7708 | 0.0708 | 118.5522 | <.0001 |
| 自我评价健康状况 | 4 | 1 | -0.2585 | 0.0689 | 14.9070 | 0.0001 |
| 体重 | | 1 | 0.0120 | 0.000728 | 272.3493 | <.0001 |

输出 7.2 提供了年龄 50 岁及以上符合 HRS 样本条件的受访者的加权和设计调整结果。这些结果表明，在控制所有其他预测因子不变的情况下，HRS 研究人群中的男性比女性患糖尿病的可能性显著较低。自我报告身体状况良好到优秀的受访者比健康状况差的受访者患糖尿病的可能性显著较低。体重越大，与糖尿病诊断的显著正相关性越强。

与其他种族类别（类别 4）相比，白人（类别 2）被诊断患糖尿病的可能性显著低于其他种族/族裔群体。这些结果将作为基于使用多重插补数据集估计的相同逻辑回归模型的结果的比较依据（见下文）。

### 7.2.3 使用 FCS 对具有任意缺失数据模式的缺失数据进行多重插补




## 带诊断迹线图的方法

FCS方法是对混合类别变量和连续变量进行多重插补缺失数据的最灵活程序，适用于任意缺失数据模式。在本示例中，演示了对二元/有序变量使用逻辑回归、对名义变量使用判别函数、对连续变量使用线性回归。

以下PROC MI代码的重点包括M=3次重复、使用体重估计均值的迹线图、NBITER=20用于20次“烧入”迭代，以及SEED=55以确保能够复制这些插补结果。与以往示例一样，我们使用合并的分层/聚类变量和2006年受访者权重来丰富插补模型并反映复杂样本设计特征。使用CLASS语句指示PROC MI将种族、性别、教育程度、自评健康、糖尿病、关节炎以及合并的分层/SECU变量视为分类变量。对于DISCRIM函数插补，我们从插补模型中省略合并的分层和SECU变量，但在逻辑回归和线性回归插补模型中包含它们。这是为了避免“超出DISCRIM函数的极限”，因为该函数设计用于连续协变量而非分类协变量。在此数据集中，有56个分层（STRATUM）和聚类变量（SECU）的值为1或2，向名义种族/族裔结果的每个级别添加56*2=112个预测变量将严重考验DISCRIM函数的假设和模型稳定性。

```
proc mi nimpute=3 data=c7_ex1 seed=55 out=c7_ex1_imp;
class racecat gender edcat selfrhealth diabetes
arthritis stratum_secu;
fcs plots=trace(mean(bodywgt)) nbiter=20 logistic
(edcat diabetes arthritis)
discrim(racecat=gender edcat selfrhealth diabetes
arthritis
/classseffect=include) regression (bodywgt);
var stratum_secu kwgtr kage gender racecat edcat
diabetes arthritis bodywgt
selfrhealth;
run;
```

## 输出 7.3：体重的FCS方差信息和参数估计

| 变量 | 组间 | 组内 | 总 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| BODYWGT | 0.001598 | 0.099324 | 0.101455 | 3580.2 | 0.021457 | 0.021437 | 0.992905 |

| 变量 | 均值 | 标准误 | 95%置信区间 | DF | 最小值 | 最大值 | Mu0 | H0: 均值=Mu0的t值 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|
| | | | 下限 | 上限 | | | | | |
| BODYWGT | 174.377744 | 0.318521 | 173.7632 | 175.0022 | 3580.2 | 174.349982 | 174.423584 | 0 | 547.46 | <.0001 |

输出7.3仅包含连续变量BODYWGT的方差信息表和参数估计表。默认情况下，仅包含连续变量输出，由于其他待插补变量为类别变量，PROC MI不会自动生成描述性输出。

## 图 7.1：体重均值的迹线图

![](img/f8b609d05b9284ef6fca8a4c867fb8cb_209_0.png)

迹线图（图7.1）包括FCS算法在每个连续“烧入”迭代（迭代1–20）和实际插补1–3（迭代21、22和23）中的体重均值估计。图中MI重复均值估计的窄范围（约174.3–174.5磅）以及无系统趋势表明，经过“烧入”迭代序列后，FCS插补算法可能已收敛到体重变量缺失值插补的合理预测分布。

## 7.2.4 使用PROC SURVEYLOGISTIC对插补数据集进行逻辑回归分析

我们的分析计划包括使用逻辑回归来研究50岁以上HRS人群中糖尿病诊断与性别、种族、自评健康和体重之间的关系。我们现在使用步骤1中的插补数据集，使用PROC SURVEYLOGISTIC及其CLASS、BY和ODS OUTPUT语句执行设计调整的逻辑回归。通过ODS OUTPUT语句，我们创建一个参数估计数据集（PARAMETERESTIMATES=）作为PROC MIANALYZE的输入。使用BY _插补_ 语句为PROC MI生成的三个插补重复数据集中的每一个生成单独的模型拟合和参数估计输出。

我们建议仔细检查PROC SURVEYLOGISTIC的参数估计输出数据集的内容和结构，以了解变量命名约定以及如何处理CLASS变量级别。为此任务，使用PROC PRINT列出回归参数输出数据集c7_ex1_est。

```
proc surveylogistic data=c7_ex1_imp;
   weight kwgtr; strata stratum; cluster secu;
   by _imputation_;
   class racecat gender edcat selfrhealth / param=ref;
   model diabetes (event='1')=gender racecat selfrhealth
   bodywgt;
   ods output parameterestimates=c7_ex1_est;
   run;

   proc print data=c7_ex1_est;
   run ;
```

## 输出 7.4：PROC SURVEYLOGISTIC的参数估计输出数据集列表

| 观察 | _插补_ | 变量 | 类别值0 | DF | 估计值 | 标准误 | Wald卡方 | 卡方概率 |
|-----|--------------|----------|-----------|----|----------|--------|-----------|-----------|
| 1 | 1 | Intercept | | 1 | -2.2748 | 0.2060 | 121.8810 | <.0001 |
| 2 | 1 | GENDER | 1 | 1 | -0.1346 | 0.0569 | 5.5849 | 0.0181 |
| 3 | 1 | RACECAT | 1 | 1 | -0.1471 | 0.1565 | 0.8837 | 0.3472 |
| 4 | 1 | RACECAT | 2 | 1 | -0.6187 | 0.1347 | 21.0873 | <.0001 |
| 5 | 1 | RACECAT | 3 | 1 | -0.1640 | 0.1528 | 1.4500 | 0.2285 |
| 6 | 1 | SELFHEALTH | 1 | 1 | -2.2243 | 0.1285 | 308.9557 | <.0001 |
| 7 | 1 | SELFHEALTH | 2 | 1 | -1.4980 | 0.1006 | 221.5312 | <.0001 |
| 8 | 1 | SELFHEALTH | 3 | 1 | -0.7383 | 0.0864 | 123.4479 | <.0001 |
| 9 | 1 | SELFHEALTH | 4 | 1 | -0.2348 | 0.0848 | 13.2147 | 0.0003 |
| 10 | 1 | BODYWGT | | 1 | 0.0121 | 0.000718 | 283.4194 | <.0001 |
| 11 | 2 | Intercept | | 1 | -2.2671 | 0.2072 | 119.7220 | <.0001 |
| 12 | 2 | GENDER | 1 | 1 | -0.1326 | 0.0568 | 5.4481 | 0.0196 |
| 13 | 2 | RACECAT | 1 | 1 | -0.1309 | 0.1579 | 0.6879 | 0.4069 |
| 14 | 2 | RACECAT | 2 | 1 | -0.6085 | 0.1363 | 19.7917 | <.0001 |
| 15 | 2 | RACECAT | 3 | 1 | -0.1627 | 0.1542 | 1.1139 | 0.2912 |
| 16 | 2 | SELFHEALTH | 1 | 1 | -2.2409 | 0.1295 | 299.4418 | <.0001 |
| 17 | 2 | SELFHEALTH | 2 | 1 | -1.4947 | 0.1008 | 219.9494 | <.0001 |
| 18 | 2 | SELFHEALTH | 3 | 1 | -0.7396 | 0.0861 | 125.2934 | <.0001 |
| 19 | 2 | SELFHEALTH | 4 | 1 | -0.2385 | 0.0844 | 13.4968 | 0.0002 |
| 20 | 2 | BODYWGT | | 1 | 0.0120 | 0.000707 | 286.6881 | <.0001 |
| 21 | 3 | Intercept | | 1 | -2.2610 | 0.2087 | 117.3303 | <.0001 |
| 22 | 3 | GENDER | 1 | 1 | -0.1351 | 0.0565 | 5.7098 | 0.0169 |
| 23 | 3 | RACECAT | 1 | 1 | -0.1309 | 0.1587 | 0.6804 | 0.4094 |
| 24 | 3 | RACECAT | 2 | 1 | -0.6049 | 0.1379 | 19.2425 | <.0001 |
| 25 | 3 | RACECAT | 3 | 1 | -0.1613 | 0.1549 | 1.0847 | 0.2976 |
| 26 | 3 | SELFHEALTH | 1 | 1 | -2.2583 | 0.1312 | 295.7101 | <.0001 |
| 27 | 3 | SELFHEALTH | 2 | 1 | -1.5218 | 0.1022 | 221.9118 | <.0001 |
| 28 | 3 | SELFHEALTH | 3 | 1 | -0.7665 | 0.0679 | 127.3913 | <.0001 |
| 29 | 3 | SELFHEALTH | 4 | 1 | -0.2609 | 0.0659 | 15.6902 | <.0001 |
| 30 | 3 | BODYWGT | | 1 | 0.0121 | 0.000718 | 282.2751 | <.0001 |

输出7.4是PROC SURVEYLOGISTIC三次重复的输出估计数据集的列表。

## 7.2.5 将PROC MIANALYZE与逻辑回归输出结合使用

接下来，我们使用PROC MIANALYZE合并MI重复分析结果，以生成参数和标准误的最终MI估计。演示了多个选项，包括CLASS语句、PARMS=(CLASSVAR=CLASSVAL)和EDF=56。MODELEFFECTS语句使用VARIABLE和CLASSVAL0变量（由SAS通过上述ODS OUTPUT语句自动创建）中的信息，以便识别每个CLASS变量的不同级别。使用EDF=56选项可确保在显著性检验中使用HRS数据的正确完整复杂样本设计自由度。

```
proc mianalyze parms(classvar=classval)=c7_ex1_est
edf=56;
class racecat gender selfrhealth;
modeleffects intercept gender racecat selfrhealth
bodywgt;
run;
```

## 输出 7.5：来自PROC MIANALYZE的方差信息和参数估计





## MIANALYZE 过程

### 模型信息

| PARMS 数据集 | WORK.CX_E1_EST |
| 插补次数 | 3 |

### 方差信息

| 参数 | 种族类别 | 性别 | 自评健康 | 组间 | 组内 | 总计 | 自由度 | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|---|---|---|
| 截距 | | | | 0.00004984 | 0.042364 | 0.043048 | 54.02 | 0.001448 | 0.001448 | 0.998517 |
| 性别 | | 1 | | 0.00001728 | 0.003222 | 0.003224 | 54.082 | 0.000714 | 0.000714 | 0.999762 |
| 种族类别 | 1 | | | 0.00005708 | 0.024890 | 0.024970 | 53.818 | 0.004677 | 0.004677 | 0.998643 |
| 种族类别 | 2 | | | 0.00009952 | 0.018584 | 0.019890 | 53.859 | 0.040807 | 0.040807 | 0.996846 |
| 种族类别 | 3 | | | 0.000161 | 0.023705 | 0.023250 | 53.499 | 0.009073 | 0.009071 | 0.996583 |
| 自评健康 | | 1 | | 0.000258 | 0.010968 | 0.011707 | 52.459 | 0.024177 | 0.024061 | 0.995226 |
| 自评健康 | | 2 | | 0.000219 | 0.010241 | 0.010533 | 51.554 | 0.028557 | 0.028513 | 0.996585 |
| 自评健康 | | 3 | | 0.000225 | 0.004465 | 0.004801 | 44.785 | 0.075445 | 0.074856 | 0.975706 |
| 自评健康 | | 4 | | 0.000213 | 0.004219 | 0.004403 | 40.087 | 0.007254 | 0.007174 | 0.978248 |
| 体重 | | | | 3.77490E-16 | 0.00000105 | 0.00000515 | 53.436 | 0.009807 | 0.009808 | 0.990722 |

### 参数估计

| 参数 | 种族类别 | 性别 | 自评健康 | 估计值 | 标准误 | 95% 置信区间 | | 自由度 | 最小值 | 最大值 | Theta0 | 参数=Theta0 | Pr > \|T\| |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 截距 | | | | -2.85753 | 0.207475 | -2.88383 | -1.85161 | 54.02 | -2.744221 | -2.290977 | 0 | -10.90 | <.0001 |
| 性别 | | 1 | | -0.154082 | 0.056781 | -0.24792 | -0.02025 | 54.082 | -0.153082 | -0.125984 | 0 | -2.36 | 0.0218 |
| 种族类别 | 1 | | | -0.138904 | 0.158039 | -0.45318 | 0.18057 | 53.818 | -0.147087 | -0.130897 | 0 | -0.88 | 0.3923 |
| 种族类别 | 2 | | | -0.019026 | 0.126901 | -0.88391 | -0.33814 | 53.859 | -0.016806 | -0.004865 | 0 | -4.47 | <.0001 |
| 种族类别 | 3 | | | -0.195350 | 0.154661 | -0.47949 | 0.14079 | 53.499 | -0.193383 | -0.161332 | 0 | -1.09 | 0.2794 |
| 自评健康 | | 1 | | -2.240418 | 0.130412 | -2.50211 | -1.97884 | 52.459 | -2.256270 | -2.224260 | 0 | -17.18 | <.0001 |
| 自评健康 | | 2 | | -1.504807 | 0.102531 | -1.71079 | -1.29882 | 51.554 | -1.521901 | -1.496555 | 0 | -14.66 | <.0001 |
| 自评健康 | | 3 | | -0.744144 | 0.095329 | -0.88773 | -0.60056 | 44.785 | -0.795450 | -0.733501 | 0 | -10.80 | <.0001 |
| 自评健康 | | 4 | | -0.244085 | 0.067101 | -0.37915 | -0.10902 | 40.087 | -0.290590 | -0.234828 | 0 | -3.64 | 0.0007 |
| 体重 | | | | 0.012038 | 0.000718 | 0.01060 | 0.01348 | 53.436 | 0.011969 | 0.012088 | 0 | 16.77 | <.0001 |

输出 7.5 包含模型信息、方差信息和参数估计表。参数估计结果表明，在其他条件不变的情况下，男性（GENDER=1）被诊断患有糖尿病的几率显著低于女性；自评健康状况更好（SELF_HEALTH=1,2）与较低的糖尿病几率相关；体重增加与糖尿病呈显著正相关。按种族/族裔比较，白人（RACECAT=2）与其他种族/族裔人群相比，糖尿病几率显著较低；然而，HRS 人群中西班牙裔和黑人（RACECAT=1,3）成年人的糖尿病几率与其他亚组人群相比没有显著差异。

## 7.2.6 完全病例分析与多重插补分析的比较

完全病例分析（输出 7.2）与多重插补分析（输出 7.5）结果的比较表明，参数估计值、标准误之间差异很小，因此从任一方法得出的最终推断性质也基本一致。在此例中，结果及相关推断的微小差异可能归因于分析变量中缺失数据量相对较低。完全病例分析与多重插补处理的结果和推断不一定总是相同。一个简单的敏感性检验——比较完全病例分析与多重插补分析的结果——是一个有用的工具，可帮助分析人员解释对多重插补处理缺失值所产生的潜在影响（推测为零或正面！），从而对其数据的分析和解释进行判断。

## 7.3 纵向癫痫发作数据的插补与分析

### 7.3.1 癫痫发作数据介绍

在第二个案例研究中，一个来自癫痫发作研究的数据集（c7_ex2）被用于演示多重插补和纵向/重复测量数据分析方法。本应用中分析的数据集包括试验期间每个两周周期内经历的癫痫发作次数；临床试验开始前八周基线期的癫痫发作次数；受试者 ID；年龄（岁）；受试者是否接受抗癫痫药物治疗或安慰剂（对照）的指示变量；以及代表四个两周周期的时间变量。在本示例中，我们修改了原始数据，使得四个癫痫发作计数变量中有一个或多个存在缺失数据。研究中共有 59 名独特个体。每个受试者有四条数据记录，分别对应四个两周观察周期。修改后的数据集结构为每个受试者多条记录的矩形数据阵列。

拟议的分析侧重于回归试验期间经历的癫痫发作次数于协变量：基线癫痫发作次数、年龄、治疗状态和时间（代表试验期间的四次测量）。我们使用广义估计方程（Liang and Zeger 1986）方法，结合泊松模型和重复语句，以考虑每个受试者两周癫痫发作计数之间缺乏独立性。

本分析中使用的变量如下：

- ID：唯一数值 ID 变量，无缺失数据，59 名独特受试者和 236 个人次测量
- TIME：数值变量，范围为 1–4，对应试验的四个两周周期，无缺失数据
- AGE：年龄（岁），无缺失数据的数值变量，范围为 18–42
- TX：治疗指示变量，使用 Progabide 的随机临床试验，编码 1=是，0=否，无缺失数据
- BASELINE：试验开始前八周基线期的癫痫发作次数除以四，以表示每两周的癫痫发作次数，数值型，无缺失数据，范围为 1–38（四舍五入）
- COUNT：在八周前试验基线后的四个连续两周周期内经历的癫痫发作次数，数值型，存在部分缺失数据，范围为 0–76

感兴趣的变量是每个两周周期的癫痫发作次数、年龄、治疗状态和基线癫痫发作测量值。我们打算使用重复测量泊松模型，将癫痫发作次数回归于年龄、治疗状态、癫痫发作测量的时间周期以及基线癫痫发作次数。

### 7.3.2 癫痫发作数据的探索性分析

数据下载后，我们首先探索 c7_ex2 数据集中的变量分布和缺失数据模式。此分析对完整数据集进行一次，并对研究中每个连续两周观察周期的癫痫发作次数再进行一次。

```
proc means data=c7_ex2 n nmiss mean min max;
var id count baseline age tx time;
run;

proc means data=c7_ex2 n nmiss mean min max;
class time;
var count;
run;
```

### 输出 7.6：癫痫发作数据的探索性分析

MEANS 过程

| 变量 | N | 缺失数 | 均值 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| ID | 238 | 0 | 168.3559322 | 101.0000000 | 238.0000000 |
| count | 217 | 19 | 7.8617512 | 0 | 76.0000000 |
| baseline | 238 | 0 | 7.8050847 | 1.5000000 | 37.7500000 |
| age | 238 | 0 | 28.3389831 | 18.0000000 | 42.0000000 |
| tx | 238 | 0 | 0.5254237 | 0 | 1.0000000 |
| time | 238 | 0 | 2.5000000 | 1.0000000 | 4.0000000 |

MEANS 过程

分析变量：count

| 时间 | 观测数 | N | 缺失数 | 均值 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|
| 1 | 59 | 53 | 6 | 7.3396226 | 0 | 40.0000000 |
| 2 | 59 | 53 | 6 | 8.0188879 | 0 | 65.0000000 |
| 3 | 59 | 57 | 2 | 8.5263158 | 0 | 78.0000000 |
| 4 | 59 | 54 | 5 | 7.5185185 | 0 | 63.0000000 |

输出 7.6 显示，有 19 条人次测量记录在 4 个癫痫发作计数中至少有 1 个缺失数据。例如，第一个两周



测量（TIME=1）有六条记录缺失数据，第二次测量有六条记录无数据，第三次有两条记录缺失数据，第四次有五条记录缺失数据。鉴于数据集采用每个受试者多条记录的长格式或多记录格式，且部分测量存在缺失数据，在插值过程中考虑每个受试者内部的依赖性非常重要。

将每个人数据阵列中的多条记录信息纳入的一种常用方法是，将数据集从每个受访者多条记录格式转换为每个受访者一条记录的结构，为每个时间点的测量使用不同命名的变量。如果不将每人多条记录重构为每人一条记录，则受访者内部的关系将无法在插值中捕获。建议对多重插值步骤进行数据集转换，但对于插值数据的后续分析，建议转换回每个受访者多条记录格式（Allison 2001）。这种方法适用于各种缺失数据问题，即每个多次测量都有一些观测数据，且时间点或重复测量的数量较少。

我们演示了整个过程，包括从多记录结构到单记录结构的数据转换、缺失值的多重插值、转换回多记录数据集以分析插值数据集，以及使用PROC MIANALYZE合并前两个MI步骤的结果。

### 7.3.3 从多记录到单记录数据的转换

59名受访者中的每一名都有多条测量记录，包含每个时期（TIME=1,2,3,4）的发作次数。下面的清单包含三名受访者的数据记录。受访者ID 101和103在COUNT变量上有一些缺失数据，而ID=102对COUNT变量具有完全观测数据。

```
proc print data=c7_ex2 (obs=12) ;
run;
```

### 输出 7.7：三名受访者的发作测量清单

| 观测 | ID | 时间 | tx | 基线 | 年龄 | 计数 |
|---|---|---|---|---|---|---|
| 1 | 101 | 1 | 1 | 19.00 | 18 | 11 |
| 2 | 101 | 2 | 1 | 19.00 | 18 | 14 |
| 3 | 101 | 3 | 1 | 19.00 | 18 | 9 |
| 4 | 101 | 4 | 1 | 19.00 | 18 | . |
| 5 | 102 | 1 | 1 | 9.50 | 32 | 8 |
| 6 | 102 | 2 | 1 | 9.50 | 32 | 7 |
| 7 | 102 | 3 | 1 | 9.50 | 32 | 9 |
| 8 | 102 | 4 | 1 | 9.50 | 32 | 4 |
| 9 | 103 | 1 | 1 | 4.75 | 20 | . |
| 10 | 103 | 2 | 1 | 4.75 | 20 | 4 |
| 11 | 103 | 3 | 1 | 4.75 | 20 | 3 |
| 12 | 103 | 4 | 1 | 4.75 | 20 | 0 |

在缺失数据插值之前，使用以下SAS代码将c7_ex2数据集转换为每个个体一条记录的数据集。我们在数据步骤中使用数组处理，尽管PROC TRANSPOSE也是另一个不错的选择。该数据集之前已按ID排序。

数据步骤代码执行多个重要步骤：

- 1. 为每个唯一受访者生成一条记录，包含四个变量，分别表示四个双周观测期的发作次数（COUNTN1-COUNTN4）；
- 2. 为四个计数变量中的每一个创建插值指示“标志”变量（插值标志变量命名为COUNTN11–COUNTN14）；
- 3. 为每个受访者输出完整的数据向量。因为我们需要每个人的一条“汇总”记录，因此只输出最后一条记录，该记录包含完整的数据数组。

请注意，每个受访者的最后一条记录包含插值步骤所需的所有变量和信息。

```
proc sort data=c7_ex2;
by id;
run;
data onerec;
array countn [4];
retain countn1-countn4;
array countni [4];
set c7_ex2;
by id;
countn(time) = count;
do i=1 to 4;
if countn[i] eq . then countni[i]=1; else
countni[i]=0;
end;
if last.id then output;
run;
proc print data=onerec (obs=3);
run;
```

### 输出 7.8：每人一条记录的数据格式清单

| 观测 | countn1 | countn2 | countn3 | countn4 | countn11 | countn12 | countn13 | countn14 | ID | 时间 | tx | 基线 | 年龄 | count | i |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 11 | 14 | 9 | . | 0 | 0 | 0 | 1 | 101 | 4 | 1 | 19.00 | 18 | . | 5 |
| 2 | 8 | 7 | 9 | 4 | 0 | 0 | 0 | 0 | 102 | 4 | 1 | 9.50 | 32 | 4 | 5 |
| 3 | . | 4 | 3 | 0 | 1 | 0 | 0 | 0 | 103 | 4 | 1 | 4.75 | 20 | 0 | 5 |

输出 7.8 列出了以每个ID一条记录格式的三名受访者的记录。输出显示，ID=101在第四次测量（COUNTN4）上有缺失数据。下一条记录（ID=102）具有完全观测数据，而ID=103仅缺少COUNTN1变量的一个值。COUNTN1–COUNTN4插值标志在需要插值时设置为1，否则设置为0。

我们现在使用不进行插值的PROC MI来检查缺失数据模式。由于为每个受试者创建了一条包含癫痫发作时间相关计数重复测量的单记录，因此我们不再能在插值模型中直接使用时间变量本身。请注意，这种纵向缺失数据多重插值方法不允许我们在插值模型中完全捕获计数的时间特定顺序——只能捕获四次重复测量之间存在的依赖关系。插值中使用的其他每个变量都是时间不变量，可以直接在插值模型中使用。

```
proc mi nimpute=0 data=onerec;
    var tx baseline age countn1-countn4;
run;
```

### 输出 7.9：发作测量的缺失数据模式

| 组 | tx | 基线 | 年龄 | countn1 | countn2 | countn3 | countn4 | 频数 | 百分比 | tx | 基线 | 年龄 | countn1 | countn2 | countn3 | countn4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | x | x | x | x | x | x | . | 41 | 89.49 | 0.550658 | 8.94122 | 28.92683 | 4.785024 | 6.951220 | 8.795098 | 0.024359 |
| 2 | x | x | x | x | x | . | . | 4 | 8.78 | 0.753000 | 8.562500 | 23.000000 | 7.750000 | 7.000000 | 4.750000 | . |
| 3 | x | x | x | x | . | . | x | 2 | 3.38 | 1.000000 | 6.875000 | 30.000000 | 6.500000 | 5.000000 | . | 5.500000 |
| 4 | x | x | x | x | . | x | x | 5 | 9.47 | 0.200000 | 9.800000 | 27.000000 | 7.800000 | . | 4.600000 | .900000 |
| 5 | x | x | x | x | . | x | . | 1 | 1.89 | 0 | 3.000000 | 31.000000 | 0.000000 | . | . | . |
| 6 | x | x | x | . | x | x | x | 8 | 10.17 | 0.500000 | 12.500000 | 24.633333 | . | 17.000000 | 27.833333 | 17.166667 |

输出 7.9 表明存在任意缺失数据模式。发作计数变量有中等数量的缺失数据，约30.5%的病例在一个或多个计数上缺失。鉴于发作计数上缺失数据的百分比中等偏高，我们将插值次数设置为M=10。

### 7.3.4 缺失数据的多重插值

在重构后的数据集准备好进行插值后，我们使用FCS PMM方法插值缺失数据。PROC MI代码的要点包括：NIMPUTE=10用于生成十个重复数据集；SEED=45用于潜在的未来插值复制；K=6选项指示SAS使用六个最接近的观测值或“邻居”来对缺失数据插值的供体值进行随机抽取。

```
proc mi nimpute=10 data=onerec seed=45 out=c7_ex2_imp;
var tx baseline age countn1-countn4;
fcs regpmm (countn1-countn4 / k=6);
run ;
```

### 输出 7.10：方差信息和参数估计

| 变量 | 组间 | 组内 | 总计 | 自由度 | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| countn1 | 0.152973 | 1.328409 | 1.498680 | 48.537 | 0.128671 | 0.114912 | 0.988839 |
| countn2 | 0.014658 | 1.702109 | 1.718120 | 55.546 | 0.009406 | 0.009338 | 0.999087 |
| countn3 | 0.008129 | 3.408976 | 3.413717 | 55.988 | 0.001879 | 0.001978 | 0.999802 |
| countn4 | 0.004533 | 1.592823 | 1.597809 | 55.92 | 0.003130 | 0.003123 | 0.999688 |

| 变量 | 均值 | 标准误 | 95%置信区间 | 自由度 | 最小值 | 最大值 | Mu0 | H0: 均值=Mu0的t值 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|
| countn1 | 7.601695 | 1.223389 | 5.139908 10.06348 | 48.537 | 6.864407 | 8.152542 | 0 | 6.21 | <.0001 |
| countn2 | 7.886306 | 1.310771 | 5.272042 10.52457 | 55.546 | 7.711864 | 8.094748 | 0 | 6.03 | <.0001 |
| countn3 | 8.372881 | 1.847625 | 4.671624 12.07414 | 55.988 | 8.288136 | 8.508475 | 0 | 4.53 | <.0001 |
| countn4 | 7.322034 | 1.264045 | 4.789788 9.85430 | 55.92 | 7.220339 | 7.409780 | 0 | 5.79 | <.0001 |

M=10插值的相对效率总体上相当高（每个插值变量均>0.98）。FMI在第一个发作计数变量上最高（.1149），反映了COUNTN1变量上较高的缺失信息量。

插值完成后，使用带有CLASS语句的PROC MEANS可以按_IMPUTATION_和相应的插值标志变量检查每个发作计数变量的均值。这组语句在SAS宏DO循环中使用，以减少代码负担并方便执行PROC MEANS分析的四个循环。

```
%macro c (v , iv );
```



%do i=1 %to 4;
proc means mean min max data=c7_ex2_imp;
var &v.&i;
class &v.&i;
run;
%end;
%mend;
%c(countn, countni)

### 输出 7.11：插补和观察癫痫发作次数的均值

MEANS 过程

分析变量：countn1

| countn1 | 观测数 | 均值 | 最小值 | 最大值 |
|---|---|---|---|---|
| 0 | 530 | 7.3396226 | 0 | 40.0000000 |
| 1 | 60 | 9.9166667 | 0 | 40.0000000 |

MEANS 过程

分析变量：countn2

| countn2 | 观测数 | 均值 | 最小值 | 最大值 |
|---|---|---|---|---|
| 0 | 530 | 8.0188679 | 0 | 65.0000000 |
| 1 | 60 | 6.8333333 | 0 | 23.0000000 |

| countn3 | 观测数 | 均值 | 最小值 | 最大值 |
|---|---|---|---|---|
| 0 | 570 | 8.5263158 | 0 | 76.0000000 |
| 1 | 20 | 4.0000000 | 0 | 12.0000000 |

| countn4 | 观测数 | 均值 | 最小值 | 最大值 |
|---|---|---|---|---|
| 0 | 540 | 7.5185185 | 0 | 63.0000000 |
| 1 | 50 | 5.2000000 | 8.881784E-16 | 15.0000000 |

插补值与观察值的均值说明了总体统计量如何变化。例如，对于时间点 2、3 和 4 的癫痫发作次数测量，插补值的均值低于观察病例的均值。情况正好相反的是时间点 1，此时插补值的均值高于实际观察值的均值（9.91 对比 7.33）。这些差异是预期之内的，反映了插补的随机性以及插补过程中固有的相关不确定性——MI 也确保这种不确定性体现在估计和推断中。最小值和最大值可用于检查每个变量的取值范围。需要注意的是，由于癫痫发作次数的缺失值采用 PMM 方法进行插补，因此最小值和最大值从不超过四个癫痫发作次数变量的观察最小值和最大值。经审查，仅凭这些结果并未显示出插补过程存在任何明显问题。

## 7.3.5 将数据转换回多记录格式以分析插补数据集

在进一步分析之前，数据集将返回至每个受试者多条记录的结构。SAS 中的纵向数据分析（通常使用 PROC MIXED、PROC GLIMMIX、PROC NLMIXED 或 PROC GENMOD 执行）一般采用“长”格式或每个分析单位多条记录的数据集。因此，我们用于插补的过程被逆转，同样采用数组处理。使用带有输出语句的 DO 循环，每个受试者、每次插补输出 4 条记录，因此我们的数据集现在包含 10 次插补 × 59 名受试者 × 4 次癫痫发作测量 = 2,360 条记录。

变量 ID、TX、BASELINE、AGE、TIME、_IMPUTATION_ 以及重构后的变量 COUNT_IMP 和 COUNT_IMPF 被保留，以供我们计划中的分析使用。

```
data c7_ex2_imp_long
(keep=id tx baseline age time count_imp count_impf _imputation_);
set c7_ex2_imp;
by _imputation_ id;
array mon [4] countn1-countn4;
array imp [4] countni1-countni4;
do i=1 to 4;
count_imp = mon [i];
count_impf= imp [i];
time=i;
output;
end;
run;
proc sort; by _imputation_ id time; run;
proc print data=c7_ex2_imp_long (obs=12);
id _imputation_ id;
run;
```

### 输出 7.12：首次插补中前三个受试者的列表

| _Imputation_ | ID | time | tx | baseline | age | count_imp | count_impf |
|---|---|---|---|---|---|---|---|
| 1 | 101 | 1 | 1 | 19.00 | 18 | 11 | 0 |
| 1 | 101 | 2 | 1 | 19.00 | 18 | 14 | 0 |
| 1 | 101 | 3 | 1 | 19.00 | 18 | 9 | 0 |
| 1 | 101 | 4 | 1 | 19.00 | 16 | 12 | 1 |
| 1 | 102 | 1 | 1 | 9.50 | 32 | 8 | 0 |
| 1 | 102 | 2 | 1 | 9.50 | 32 | 7 | 0 |
| 1 | 102 | 3 | 1 | 9.50 | 32 | 9 | 0 |
| 1 | 102 | 4 | 1 | 9.50 | 32 | 4 | 0 |
| 1 | 103 | 1 | 1 | 4.75 | 20 | 2 | 1 |
| 1 | 103 | 2 | 1 | 4.75 | 20 | 4 | 0 |
| 1 | 103 | 3 | 1 | 4.75 | 20 | 3 | 0 |
| 1 | 103 | 4 | 1 | 4.75 | 20 | 0 | 0 |

输出 7.12 突出显示了新数据集中 10 次 MI 重复的第一次（_Imputation_=1）中 ID 为 101、102 和 103 的值。TIME 变量返回 1 到 4 的值，TX 对每个受试者的每条记录要么是 1 要么是 0，而基线癫痫发作次数和年龄变量（AGE）均重复 4 次。

## 7.3.6 插补数据集的回归分析

我们使用泊松回归分析插补数据，将癫痫发作次数对时间、治疗状态、基线癫痫发作次数和年龄进行回归。由于每个受试者的癫痫发作次数为重复测量，且这些次数之间存在固有依赖性，我们使用带有 REPEATED 语句的 PROC GENMOD。CLASS 语句将 TIME 和 ID 声明为分类变量。我们指定协方差矩阵为一个时间周期的自回归结构（AR=(1)），并使用 LINK=LOG 和 DIST=POISSON 请求泊松回归。名为 c7_ex2_out_genmod 的输出数据集通过 ODS OUTPUT GEEEmpPEst= 语句保存。在此，ODS 表名称默认对应 GEE 经验估计和稳健标准误。

```
proc genmod data=c7_ex2_imp_long;
by _imputation_ ; class time id;
model count_imp=time age tx baseline / dist=poisson
link=log;
repeated subject=id / type=ar(1);
ods output GEEEmpPEst=c7_ex2_out_genmod;
run;
proc print data=c7_ex2_out_genmod;
run;
```

### 输出 7.13：按插补列出的泊松回归估计

| Obs | _Imputation_ | Parm | Level1 | Estimate | Stderr | LowerCL | UpperCL | Z | ProbZ |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Intercept | | 0.4023 | 0.3949 | -0.3718 | 1.1763 | 1.02 | 0.3084 |
| 2 | 1 | time | 1 | -0.0508 | 0.1907 | -0.4242 | 0.3231 | -0.27 | 0.7909 |
| 3 | 1 | time | 2 | 0.0947 | 0.0736 | -0.0506 | 0.2289 | 1.15 | 0.2499 |
| 4 | 1 | time | 3 | 0.1562 | 0.1225 | -0.0839 | 0.3962 | 1.28 | 0.2023 |
| 5 | 1 | time | 4 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | . | . |
| 6 | 1 | age | | 0.0286 | 0.0121 | 0.0048 | 0.0524 | 2.36 | 0.0184 |
| 7 | 1 | tx | | -0.1862 | 0.1606 | -0.5009 | 0.1285 | -1.16 | 0.2461 |
| 8 | 1 | baseline | | 0.0622 | 0.0052 | 0.0721 | 0.0923 | 15.94 | <.0001 |
| 9 | 2 | Intercept | | 0.4596 | 0.3748 | -0.2750 | 1.1942 | 1.23 | 0.2201 |
| 10 | 2 | time | 1 | 0.0469 | 0.1465 | -0.2402 | 0.3340 | 0.32 | 0.7486 |
| 11 | 2 | time | 2 | 0.0685 | 0.0705 | -0.0697 | 0.2067 | 0.97 | 0.3311 |
| 12 | 2 | time | 3 | 0.1124 | 0.1267 | -0.1360 | 0.3608 | 0.89 | 0.3750 |
| 13 | 2 | time | 4 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | . | . |
| 14 | 2 | age | | 0.0278 | 0.0115 | 0.0051 | 0.0504 | 2.41 | 0.0162 |
| 15 | 2 | tx | | -0.2479 | 0.1794 | -0.5994 | 0.1036 | -1.38 | 0.1669 |
| 16 | 2 | baseline | | 0.0838 | 0.0052 | 0.0736 | 0.0939 | 16.16 | <.0001 |

输出 7.13 列出了 PROC GENMOD 生成的输出数据集（仅显示前两次重复）。请注意参数估计及其对应水平的组织方式。由于 TIME 变量的水平完全包含在 LEVEL1 变量中，因此在 PROC MIANALYZE 中使用 PARMS(CLASSVAR=LEVEL) 语法是合适的。

```
proc mianalyze parms(classvar=level)=c7_ex2_out_genmod;
class time;
modeleffects intercept time age tx baseline;
run;
```

### 输出 7.14：癫痫发作次数模型的模型、方差和参数信息

### MIANALYZE 过程

### 模型信息

| | |
|---|---|
| PARMS 数据集 | WORK.CT_EX2_OUT_GENMOD |
| 插补次数 | 10 |

### 方差信息

| 参数 | time | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|---|
| intercept | | 0.001330 | 0.143244 | 0.144706 | 88098 | 0.010211 | 0.010130 | 0.998968 |
| time | 1 | 0.002382 | 0.023146 | 0.025767 | 870.01 | 0.113225 | 0.103787 | 0.989730 |
| time | 2 | 0.000330 | 0.005508 | 0.005899 | 3272.6 | 0.065632 | 0.062380 | 0.993901 |
| time | 3 | 0.000221 | 0.015514 | 0.015758 | 3796.1 | 0.015695 | 0.015505 | 0.998452 |
| time | 4 | 0 | 0 | 0 | . | . | . | . |
| age | | 0.000000683 | 0.000137 | 0.000138 | 18051.1 | 0.007111 | 0.007072 | 0.999289 |
| tx | | 0.000651 | 0.030454 | 0.031169 | 17068 | 0.023503 | 0.023077 | 0.997098 |
| baseline | | 0.000000925 | 0.000026299 | 0.000027317 | 6498 | 0.038692 | 0.037547 | 0.996259 |

### 参数估计

| 参数 | time | 估计值 | 标准误 | 下限置信限 | 上限置信限 | DF | 最小值 | 最大值 | Theta0 | Parameter=Theta0 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|---|---|
| intercept | | 0.441011 | 0.380403 | -0.30458 | 1.189597 | 88099 | 0.402258 | 0.527320 | 0 | 1.16 | 0.2483 |
| time | 1 | 0.038407 | 0.160520 | -0.27864 | 0.354368 | 870.01 | -0.050652 | 0.122375 | 0 | 0.24 | 0.8110 |
| time | 2 | 0.078296 | 0.079807 | -0.07232 | 0.228914 | 3272.6 | 0.044951 | 0.102838 | 0 | 1.02 | 0.3081 |
| time | 3 | 0.134109 | 0.125529 | -0.11193 | 0.380150 | 3799.1 | 0.112429 | 0.159161 | 0 | 1.07 | 0.2854 |
| time | 4 | 0 | 0 | . | . | . | 0 | 0 | 0 | . | . |
| age | | 0.027882 | 0.011730 | 0.00498 | 0.050843 | 18051.1 | 0.025945 | 0.028882 | 0 | 2.37 | 0.0176 |
| tx | | -0.238440 | 0.178549 | -0.58450 | 0.107604 | 17068 | -0.279650 | -0.186240 | 0 | -1.35 | 0.1786 |
| baseline | | 0.093764 | 0.005227 | 0.07352 | 0.094009 | 6498 | 0.082227 | 0.095938 | 0 | 16.03 | <.0001 |

根据输出 7.14，在保持所有其他协变量不变的情况下，年龄和基线癫痫发作次数是临床试验期间癫痫发作的正向且显著的预测因子。在泊松回归模型中控制其他因素后，无论是癫痫试验治疗（TX）还是试验期间的观察时间段，都不会导致癫痫发作次数发生显著变化。本分析中的方差和标准误通过 PROC GENMOD 中的 REPEATED 语句以及 PROC MIANALYZE 的合并估计，对个体的重复测量和插补变异性均进行了调整。





### 7.4 摘要

第7章展示了多重插补在两个案例研究中的应用。在第一个案例研究中，我们将完整病例分析的设计调整后的逻辑回归结果与同一数据集（使用多重插补处理的HRS 2006数据集）的设计调整后的逻辑回归结果进行比较。该比较调查了对缺失数据不采取任何措施与在复杂样本设计数据集中使用多重插补来处理缺失数据问题之间的影响。

第二个案例研究介绍了缺失数据的多重插补以及随后对癫痫纵向观察和临床试验中治疗影响的分析。我们介绍这些案例研究，为日常工作中处理类似复杂缺失数据问题的分析人员提供实用指导。

# 第8章：为PROC MIANALYZE准备数据集

- 8.1 为在PROC MIANALYZE中使用而准备数据集
- 8.2 大联盟棒球运动员薪水的插补
- 8.3.1 为在PROC MIANALYZE中使用而准备的PROC GLM输出数据集
- 8.3.2 为在PROC MIANALYZE中使用而准备的PROC MIXED输出数据集
- 8.4 NCS-R数据的插补
- 8.5 为在PROC MIANALYZE中使用而准备的PROC SURVEYPHREG输出数据集
- 8.6 摘要

## 8.1 为在PROC MIANALYZE中使用而准备数据集

第8章介绍了基于MLB棒球运动员薪水数据集的两个分析以及基于国家共病调查-复制（NCS-R）数据集的第三个分析。本章的重点是演示MI步骤2输出数据集的准备，以便随后输入到PROC MIANALYZE的“合并”步骤（步骤3）。

PROC MIANALYZE可用于对各种SAS标准和SURVEY过程进行多重插补估计和推断。但是，根据标准或SURVEY过程产生的输出类型，为随后输入到PROC MIANALYZE而准备输出数据集的方法可能有所不同。本章中的案例研究将重点介绍多种常用SAS分析过程输出数据集的特殊准备工作。

可以读入PROC MIANALYZE的数据集类型在过程文档的“输入数据集”部分中有详细说明。作为回顾，以下文本重复了SAS/STAT MIANALYZE文档中关于单变量和多变量推断的输入数据集类型的选定信息。

您可以根据请求的推断类型指定输入数据集。对于单变量推断，可以使用以下选项之一：

- DATA= 数据集
- DATA=EST、COV或CORR数据集
- PARMS= 数据集

对于多变量推断（包括对参数的线性假设检验），可以使用以下选项组合之一：

- DATA=EST、COV或CORR数据集
- PARMS= 和 COVB= 数据集
- PARMS=、COVB= 和 PARMINFO= 数据集
- PARMS= 和 XPXI= 数据集

对于基于置信区间或Student t检验的单变量推断（参见第2.5.2节），输入到PROC MIANALYZE所需的统计量是参数估计值，以及显式或推导的标准误差，即标准误差（显式）或可以从中推导标准误差的协方差矩阵。对于涉及多参数假设Wald F检验的多变量推断（参见第2.6节），需要参数估计值和参数估计值的协方差矩阵来生成线性假设检验。表8.1中概述的数据集组合展示了如何组织这些信息。

### 8.2 大联盟棒球运动员薪水的插补

对于在第8.3.1节和第8.3.2节中介绍的两个回归示例，我们使用在第5章中最初介绍的MLB薪水数据集。对于这两个示例，只有球员薪水（SALARY）需要插补。

在这些示例中，我们使用以下变量：

- BATTING_AVERAGE：打击率，连续且完全观察
- ON_BASE_PERCENTAGE：上垒率，连续且完全观察
- HOMERUNS：本垒打数，连续且完全观察
- RUNS_BATTED_IN：打点数，连续且完全观察
- WALKS：保送数，连续且完全观察
- STRIKE_OUTS：三振数，连续且完全观察
- STOLEN_BASES：盗垒数，连续且完全观察
- ERRORS：失误数，连续且完全观察
- ARBITRATION：球员是否处于仲裁过程的指示器，二进制（0=否，1=是）且完全观察
- IMPUTE_SALARY：薪水插补值的指示器，在数据步骤中创建的二进制变量
- SALARY：1992年薪水（千美元），连续且存在一些缺失数据

第一步是使用默认MCMC方法和SEED、ROUND、MIN及MAX选项对SALARY变量的缺失数据进行插补，并将输出数据集保存到outc8ex1。接下来，创建一个名为ERRORS_CAT的分类变量，其值为1=9+失误和2=0-8失误（1992年）。此新数据集存储为outc8ex1_1，并将在第8.3.1节和第8.3.2节中使用。

```
proc mi data=c8_ex1 out=outc8ex1 seed=2012 nimpute=5
round=.01
min= 109
max= 6100;
var Batting_average On_base_percentage HomeRuns
Runs_batted_in Walks Strike_Outs Stolen_bases Errors
arbitration;
run;

data outc8ex1_1;
set outc8ex1;
if errors >= 0 and errors <=8 then errors_cat=2;
else if 9 <= errors then errors_cat=1;
run;
```

### 8.3.1 为在PROC MIANALYZE中使用而准备的PROC GLM输出数据集

示例8.3.1输入由PROC MI生成的outc8ex1_1数据集，并使用PROC GLM执行线性回归分析。该分析估计球员薪水（SALARY）对上垒率（ON_BASE_PERCENTAGE）、本垒打数（HOMERUNS）、失误数（ERRORS_CAT）以及球员是否参与仲裁（ARBITRATION）的线性回归。ERRORS_CAT在CLASS语句中声明为分类变量。请注意，必须在PROC GLM的MODEL语句中包含SOLUTIONS选项，以获得基于参考类别方法的ERRORS_CAT变量固定效应回归参数估计值，该变量在CLASS语句中使用。默认情况下，当PROC GLM输出参数估计值时，最高编号类别ERRORS_CAT=2将作为参考类别。

ODS OUTPUT语句创建一个名为glmest的参数估计数据集。此数据集包含回归参数估计值和标准误差，这些是PROC MIANALYZE在MI“合并步骤”（即本书中提到的步骤3）中所需的必要输入。

```
proc glm data=outc8ex1_1;
class errors_cat;
model salary = on_base_percentage homeruns errors_cat
arbitration /solution;
ods output parameterestimates=glmest;
by _imputation_ ;
run;
proc print data=glmest;
run;
```

### 输出8.1：“glmest”数据集的部分打印输出（M=5中的插补重复1和2）

| Obs | _Imputation_ | 因变量 | 参数 | 估计值 | 偏差 | 标准误 | t值 | 概率 |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 薪水 | 截距 | -858.368390 | 1 | 359.447219 | -2.39 | 0.0175 |
| 2 | 1 | 薪水 | 上垒率 | 4695.492116 | 0 | 1139.509632 | 4.12 | <.0001 |
| 3 | 1 | 薪水 | 本垒打 | 74.812057 | 0 | 5.777662 | 12.95 | <.0001 |
| 4 | 1 | 薪水 | 失误类别 1 | -48.796042 | 1 | 113.552840 | -0.43 | 0.6677 |
| 5 | 1 | 薪水 | 失误类别 2 | 0.000000 | 1 | . | . | . |
| 6 | 1 | 薪水 | 仲裁 | 492.279183 | 0 | 302.237807 | 1.63 | 0.1043 |
| 7 | 2 | 薪水 | 截距 | -859.625521 | 1 | 365.713107 | -2.62 | 0.0091 |
| 8 | 2 | 薪水 | 上垒率 | 4972.315755 | 0 | 1159.373579 | 4.20 | <.0001 |
| 9 | 2 | 薪水 | 本垒打 | 77.184899 | 0 | 5.878378 | 13.13 | <.0001 |
| 10 | 2 | 薪水 | 失误类别 1 | -15.609539 | 1 | 115.532296 | -0.14 | 0.8922 |
| 11 | 2 | 薪水 | 失误类别 2 | 0.000000 | 1 | . | . | . |
| 12 | 2 | 薪水 | 仲裁 | 487.766396 | 0 | 307.508217 | 1.59 | 0.1136 |

输出8.1详细说明了M=5插补重复数据集中前两个的回归输出结构和内容。变量PARAMETER包含截距项和线性回归模型中每个自变量的标签。请注意，ERRORS_CAT变量在回归模型的GLM输出中由2个指示变量表示。类别2是建模此分类预测器效应的参考类别，因此其估计值为0.0，标准误差和相应的Student t统计量为缺失值。

变量PARAMETER的值由根预测器名称ERRORS_CAT、空格和指示变量编号（1或2）组成。因为“errors_cat 1”和“errors_cat 2”是



不是有效的 SAS 变量名称，必须在用于 PROC MIANALYZE 之前处理以创建有效的 SAS 名称。可以通过使用 SAS 函数来实现，如下所示。有关此方法的更多详细信息，请参阅 http://support.sas.com/kb/48/700.html。

以下 DATA 步骤使用 IF 语句仅选择 ERRORS_CAT（值为 1 和 2）的参数行（仅将其视为 CLASS 变量）。然后，SCAN 函数从 PARAMETER 变量中提取第一个级别或第二个单词。在此示例中，这将是数字 1 或 2。INDEXW 函数确定第一个级别的位置，SUBSTR 函数从该位置选择信息到字符串末尾。此过程提供级别列表，而 COMPRESS 函数从级别列表中删除空格，并使用相同的变量前缀 ‘errors_cat’ 以确保 PARAMETER 中的最终值是有效的 SAS 名称（当级别为数字时）。此方法可推广到涉及交互作用和有效 SAS 命名问题的其他情况。在此示例中，我们只有一个 CLASS 变量需要处理，但类似的代码可用于包含多个 CLASS 变量的更复杂情况。

```
data glmest;
set glmest;
if parameter in (‘errors_cat 1’, ‘errors_cat 2’)
then do;
FirstLevel = scan(parameter,2,’ ’);
LevelsPos = indexw(parameter,FirstLevel);
LevelsList = substr(parameter,LevelsPos);
parameter = ‘errors_cat’ || (compress(LevelsList));
end;
run;
proc print;
run;
```

## 输出 8.2: 已处理 glmest 数据集的部分列表

| 观察号 | 插补次数 | 因变量 | 参数 | 估计值 | 偏差 | 标准误 | t 值 | 概率 | 第一级别 | 级别位置 | 级别列表 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 薪水 | 截距 | -658.386390 | 1 | 395.447219 | -2.39 | 0.0175 | . | . | |
| 2 | 1 | 薪水 | 上垒率 | 4655.482118 | 0 | 1138.509632 | 4.12 | <.0001 | . | . | |
| 3 | 1 | 薪水 | 本垒打 | 74.812087 | 0 | 5.777862 | 12.96 | <.0001 | . | . | |
| 4 | 1 | 薪水 | errors_cat1 | -48.789042 | 1 | 113.552840 | -0.43 | 0.6677 | 1 | 20 | 1 |
| 5 | 1 | 薪水 | errors_cat2 | 0.000000 | 1 | . | . | . | 2 | 20 | 2 |
| 6 | 1 | 薪水 | 仲裁 | 492.279183 | 0 | 302.239067 | 1.63 | 0.1043 | . | . | |
| 7 | 2 | 薪水 | 截距 | -965.625521 | 1 | 365.713107 | -2.62 | 0.0091 | . | . | |
| 8 | 2 | 薪水 | 上垒率 | 4672.315765 | 0 | 1159.375579 | 4.03 | <.0001 | . | . | |
| 9 | 2 | 薪水 | 本垒打 | 77.184589 | 0 | 5.873978 | 13.14 | <.0001 | . | . | |
| 10 | 2 | 薪水 | errors_cat1 | -15.669639 | 1 | 115.532256 | -0.14 | 0.8922 | 1 | 20 | 1 |
| 11 | 2 | 薪水 | errors_cat2 | 0.000000 | 1 | . | . | . | 2 | 20 | 2 |
| 12 | 2 | 薪水 | 仲裁 | 487.766398 | 0 | 307.506217 | 1.59 | 0.1138 | . | . | |

输出 8.2 显示，ERRORS_CAT 参数现在采用有效的 SAS 变量名称格式。接下来，数据集按 _IMPUTATION_ 排序，并最终作为输入提供给 PROC MIANALYZE。在以下 MIANALYZE 代码中，ERRORS_CAT1 与 INTERCEPT 和其他模型协变量一起直接用于 MODELEFFECTS 语句。ERRORS_CAT2 未包含在 MODELEFFECTS 语句中，因为它对应于 PROC GLM 回归模型中的参考类别，因此该效应级别的参数和标准误由 PROC GLM 输出为 "0" 或缺失值。

```
proc sort data=glmest;
by _imputation_;
run;
proc mianalyze parms=glmest;
modeleffects intercept on_base_percentage homeruns
errors_cat1 arbitration;
run;
```

## 输出 8.3: 来自 PROC MIANALYZE 的方差信息和参数估计

| 模型信息 |
|---|---|
| PROC 数据集 | WORK.GLMEST |
| 插补次数 | 5 |

| 方差信息 |
|---|---|---|---|---|---|---|---|
| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加量 | 缺失信息比例 | 相对效率 |
| 截距 | 11855 | 129014 | 143240 | 405.51 | 0.110270 | 0.103728 | 0.979876 |
| 上垒率 | 130268 | 1286585 | 1452907 | 345.54 | 0.120964 | 0.112713 | 0.977954 |
| 本垒打 | 2.072394 | 33.332615 | 36.819468 | 829.83 | 0.074606 | 0.071983 | 0.985570 |
| errors_cat1 | 516.725638 | 12787 | 13495 | 1894.8 | 0.046199 | 0.046502 | 0.990597 |
| 仲裁 | 496.191035 | 91214 | 91810 | 90999 | 0.009528 | 0.008508 | 0.998700 |

| 参数估计 |
|---|---|---|---|---|---|---|---|---|---|
| 参数 | 估计值 | 标准误 | 95% 置信区间 | | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > |t| |
| | | | 下限 | 上限 | | | | | | |
| 截距 | -878.634716 | 378.407472 | -1622.84 | -134.429 | 402.51 | -987.990301 | -700.623348 | 0 | -2.32 | 0.0208 |
| 上垒率 | 4532.210888 | 1205.95916 | 2261.43 | 7002.989 | 345.54 | 4041.355589 | 4961.871187 | 0 | 3.84 | 0.0001 |
| 本垒打 | 77.209731 | 5.994938 | 65.46 | 88.957 | 829.83 | 74.812057 | 78.828025 | 0 | 12.90 | <.0001 |
| errors_cat1 | -50.434996 | 116.170026 | -278.27 | 177.400 | 1894.8 | -73.508338 | -15.669939 | 0 | -0.43 | 0.9642 |
| 仲裁 | 508.202299 | 303.009919 | -85.68 | 1102.081 | 90999 | 497.769396 | 532.728284 | 0 | 1.68 | 0.0935 |

输出 8.3 包含 PROC MIANALYZE 步骤的常规方差信息和参数估计。

## 8.3.2 用于 PROC MIANALYZE 的 PROC MIXED 输出数据集

示例 8.3.2 使用 PROC MIXED 而非 PROC GLM 重复了 8.3.1 的回归分析。此示例说明了为准备 PROC MIXED 参数输出数据集及 COVB 数据集以供 PROC MIANALYZE 输入所需的特殊处理。我们演示了在 MIANALYZE 中使用多变量检验，并展示了在 PROC MIXED 模型中使用错误数较多（9+）的二元指标，而非在 CLASS 语句中使用 ERRORS_CAT 变量。由于 PROC MIANALYZE 中 CLASS 语句不能与 TEST 语句一起使用，因此需要这些步骤。

我们首先在 DATA 步骤中创建 9+ 错误的指标（HIGHERROS）。然后，在 PROC MIXED 中，模型语句上的 SOLUTION 选项请求固定效应解。ODS OUTPUT 语句创建名为 mixedest 的数据集，包含固定效应参数估计值和标准误，以及名为 mixedcovb 的 COVB 数据集。

```
data outc8ex1_1;
set outc8ex1_1;
higherrors=(errors_cat=1) ;
run;
proc mixed data=outc8ex1_1;
model salary = on_base_percentage homeruns higherrors
arbitration / solution
covb;
ods output solutionf=mixedest covb=mixedcovb;
by _imputation_;
run ;
proc print data=mixedest noobs;
run ;
```

## 输出 8.4: mixedest 数据集中固定效应的部分列表（MI 重复 1 和 2）

| 插补次数 | 效应 | 估计值 | 标准误 | DF | t 值 | 概率 |
|---|---|---|---|---|---|---|
| 1 | 截距 | -858.39 | 359.45 | 332 | -2.39 | 0.0175 |
| 1 | 上垒率 | 4695.49 | 1139.51 | 332 | 4.12 | <.0001 |
| 1 | 本垒打 | 74.8121 | 5.7777 | 332 | 12.95 | <.0001 |
| 1 | higherrors | -48.7980 | 113.55 | 332 | -0.43 | 0.6877 |
| 1 | 仲裁 | 492.28 | 302.24 | 332 | 1.63 | 0.1043 |
| 2 | 截距 | -959.63 | 365.71 | 332 | -2.62 | 0.0091 |
| 2 | 上垒率 | 4872.32 | 1159.37 | 332 | 4.20 | <.0001 |
| 2 | 本垒打 | 77.1849 | 5.8784 | 332 | 13.13 | <.0001 |
| 2 | higherrors | -15.8699 | 115.53 | 332 | -0.14 | 0.8922 |
| 2 | 仲裁 | 487.77 | 307.51 | 332 | 1.59 | 0.1138 |

输出 8.4 列出了 mixedest 数据集中唯一参数解的列表（仅限插补重复 #1 和 #2）。输出显示 PROC MIXED 线性模型的参数估计值和标准误如何存储在名为 EFFECT、ESTIMATE 和 STDERR 的变量中。由于我们还保存了名为 mixedcovb 的协方差数据集，因此 PROC MIANALYZE 语句上需要使用 PARMS=MIXEDest 和 COVB(EFFECTVAR=ROWCOL)=MIXCOVB。TEST 语句执行的多变量检验需要这两个数据集。MODELEFFECTS 语句包括 INTERCEPT 和其他协变量，顺序与 PROC MIXED 中建立的一致。带有 MULT 选项的 TEST 语句请求对两个参数（本垒打和上垒率）进行联合 F 检验。

```
proc mianalyze parms=mixedest
  covb(effectvar=rowcol)=mixedcovb;
  modeleffects intercept on_base_percentage homeruns
    higherrors arbitration;
  test homeruns,on_base_percentage / mult;
run;
```

## 输出 8.5: 来自 PROC MIANALYZE 的参数估计和多变量检验结果

| | |
|---|---|
| PARMS 数据集 | WORK.MIXEST |
| COVB 数据集 | WORK.MIXEDCOVB |
| 插补次数 | 5 |

| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加量 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| 截距 | 11655 | 129014 | 143240 | 405.51 | 0.110270 | 0.103728 | 0.979876 |
| 上垒率 | 130298 | 1296558 | 1452967 | 345.94 | 0.120564 | 0.112713 | 0.977954 |
| 本垒打 | 2.072394 | 33.32615 | 35.619468 | 629.83 | 0.074608 | 0.071063 | 0.986570 |
| higherrors | 516.725638 | 12375 | 134936 | 1934.8 | 0.046159 | 0.044952 | 0.990587 |
| 仲裁 | 496.191035 | 91214 | 91810 | 95099 | 0.006528 | 0.006506 | 0.996700 |





| 参数 | 估计值 | 标准误 | 95% 置信区间下限 | 95% 置信区间上限 | 自由度 | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|---|
| 截距 | -478.634718 | 378.470472 | -1622.64 | -1424.60 | 465.51 | 987.990301 | -700.623348 | 0 | -2.32 | 0.0208 |
| on_base_percentage | 4532.106865 | 1205.369516 | 2261.43 | 7002.989 | 346.454 | 4641.356568 | 4961.671187 | 0 | 3.84 | 0.0001 |
| homeruns | 77.209731 | 5.964938 | 65.48 | 88.957 | 823.83 | 74.812057 | 78.826025 | 0 | 12.90 | <.0001 |
| higherrors | -50.434956 | 116.170056 | -278.27 | 177.400 | 1894.8 | -73.508338 | -15.898939 | 0 | -0.43 | 0.6642 |
| arbitration | 509.202296 | 303.000919 | -85.68 | 1102.081 | 90599 | 497.786396 | 532.723294 | 0 | 1.68 | 0.0935 |

### 输出 8.6：来自 PROC MIANALYZE 的参数估计和多元检验结果

### MIANALYZE 过程检验：检验 1

| 参数 | 截距 | on_base_percentage | homeruns | higherrors | arbitration | C |
|---|---|---|---|---|---|---|
| TestPrm1 | 0 | 0 | 1.000000 | 0 | 0 | 0 |
| TestPrm2 | 0 | 1.000000 | 0 | 0 | 0 | 0 |

| 参数 | 组间方差 | 组内方差 | 总方差 | 自由度 | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| TestPrm1 | 2.072394 | 33.332315 | 35.819498 | 529.83 | 0.074068 | 0.071693 | 0.958570 |
| TestPrm2 | 130268 | 1296685 | 1452907 | 345.54 | 0.120564 | 0.112713 | 0.977964 |

| 参数 | 估计值 | 标准误 | 95% 置信区间下限 | 95% 置信区间上限 | 自由度 | 最小值 | 最大值 | C | H0: 参数=C 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|---|
| TestPrm1 | 77.209731 | 5.964938 | 65.462 | 88.957 | 829.83 | 74.812057 | 78.826025 | 0 | 12.90 | <.0001 |
| TestPrm2 | 4632.210888 | 1205.365910 | 2261.433 | 7002.989 | 345.54 | 4041.355598 | 4961.671187 | 0 | 3.84 | 0.0001 |

| 方差平均相对增加 | 分子自由度 | 分母自由度 | H0: 参数=Theta0 的 F 值 | Pr > F |
|---|---|---|---|---|
| 0.100860 | 2 | 289.87 | 114.74 | <.0001 |

PROC MIANALYZE（输出 8.5 和 8.6）的参数估计与第 8.3.1 节中展示的 PROC GLM 分析结果一致，无论使用哪个过程——PROC MIXED 或 PROC GLM——都会得出相同的推断。多元推断表显示 Wald F 统计量为 Fdf=2,289= 114.74，p < .0001，表明本垒打和上垒率的回归系数联合显著不等于零。

## 8.4 NCS-R 数据的插补

下一个应用使用国家共病调查-复制（NCS-R）第二部分的数据。工作数据集称为 c8_ex2，包含 n=5,692 条个体记录。除 MDE（终身重度抑郁发作的二元指标，1=是，0=否）和 EDUCAT（1=0–11 年教育，2=12 年教育，3=13–15 年教育，4=16+ 年教育）外，所有变量均完全观测。出于演示目的，原始 NCS-R 数据中的缺失值是任意生成的。

本示例中使用的变量：

- INC_RSP：受访者收入，无缺失数据的连续变量
- SEX：性别（0=男，1=女），无缺失数据的分类变量
- AGE：受访时年龄，无缺失数据的连续变量
- SECU：复杂抽样设计聚类变量，无缺失数据的分类变量（取值为 1 或 2）
- STR：复杂抽样设计分层变量，无缺失数据的分类变量
- STR_SECU：分层和 SECU 的组合变量，无缺失数据的分类变量
- FINALP2WT：第二部分最终权重，无缺失数据的连续变量
- RACE_CAT_：种族（1=西班牙裔，2=非西班牙裔黑人，3=其他，4=白人），无缺失数据的分类变量
- DSM_GAD：DSM-IV 广泛性焦虑障碍的二元指标（1=是，5=否），无缺失数据的分类变量
- GAD_OND：被诊断为 GAD 的人的发病年龄（DSM_GAD=1），连续变量，若未发生 GAD 发病则为发病年龄或缺失数据。若被诊断为 GAD 障碍，则发病年龄无缺失数据
- EDUCAT：4 类教育（1=0–11 年教育，2=12 年教育，3=13–15 年教育，4=16+ 年教育），存在一些缺失数据
- MDE：重度抑郁发作指标，分类变量（1=是，0=否），存在一些缺失数据

和往常一样，评估缺失数据模式和变量特定的缺失数据率是重要的第一步。以下代码生成缺失数据模式网格和每个变量的选定单变量统计量。

```
proc mi data=c8_ex2 nimpute=0 simple;
 var inc_rsp sex age str_secu finalp2wt racecat_ dsm_gad
 educat mde;
 run;
```

### 输出 8.7：NCS-R 数据集的缺失数据模式和单变量统计量

| 组 | inc_rsp | sex | age | str_secu | finalp2wt | racecat_ | DSM_GAD | educat | mde | 频数 | 百分比 | inc_rsp | age | str_secu | finalp2wt | DSM_GAD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | X | X | X | X | X | . | 5292 | 82.97 | 248025 | 43.524414 | 265.295851 | 0.992335 | 4.467120 |
| 2 | X | X | X | X | X | X | X | . | . | 165 | 2.30 | 27214 | 41.690000 | 271.103020 | 1.004961 | 4.515192 |
| 3 | X | X | X | X | X | X | X | . | X | 235 | 4.13 | 23170 | 45.144928 | 291.769587 | 1.112958 | 4.942593 |

| 变量 | 样本量 | 均值 | 标准差 | 最小值 | 最大值 | 缺失值计数 | 缺失值百分比 |
|---|---|---|---|---|---|---|---|
| inc_rsp | 5992 | 24807 | 26877 | 0 | 125000 | 0 | 0.00 |
| age | 5992 | 43.7807 | 16.57940 | 17.00000 | 98.00000 | 0 | 0.00 |
| str_secu | 5992 | 265.2354 | 111.54969 | 11.00000 | 422.00000 | 0 | 0.00 |
| finalp2wt | 5992 | 1.00000 | 0.35823 | 0.11441 | 10.10207 | 0 | 0.00 |
| DSM_GAD | 5992 | 4.47578 | 1.34989 | 1.00000 | 5.00000 | 0 | 0.00 |

输出 8.7 详细说明了 c8_ex2 数据集中缺失数据的数量和模式。变量 EDUCAT 和 MDE 各自存在缺失数据，所有其他变量均完全观测。PROC MI 生成的缺失数据模式网格表明存在任意缺失数据模式，约 7% 的病例具有一个或多个缺失值。

以下 PROC MI 代码使用 FCS 方法对 MDE 和 EDUCAT 变量进行多重插补，该方法适用于此数据集中识别的任意缺失数据模式。选择逻辑回归来对二元（MDE）和序数（EDUCAT）分类变量的缺失值建模预测分布。

```
proc mi data=c8_ex2 nimpute=5 seed=21 out=c8_imp_fcs;
class sex racecat_ educat str_secu mde dsm_gad;
fcs nbiter=20 logistic (educat) logistic (mde);
var inc_rsp sex age str_secu finalp2wt racecat_ dsm_gad
educat mde;
run;
```

CLASS 语句将插补模型中的多个变量声明为分类类型，SAS 将自动生成指示变量以表示预测回归模型中这些变量的水平。VAR 语句列出了插补模型中包含的变量。使用 FCS 方法时，每次迭代中变量插补的顺序默认为 ORDER=FREQ，即从最常观察到最不常观察。

### 输出 8.8：模型信息和 FCS 模型规范

| 模型信息 |
|---|
| 数据集 | WORK.C8_EX2 |
| 方法 | FCS |
| 插补次数 | 5 |
| 预迭代次数 | 20 |
| 随机数生成器种子 | 21 |

| 方法 | 插补变量 |
|---|---|
| 回归 | inc_rsp sex age finalp2wt |
| 逻辑回归 | educat mde |
| 判别函数 | str_secu racecat_ DSM_GAD |

输出 8.8 提供了关于插补的信息，包括 M=5 次插补以及用于对 MDE 和 EDUCAT 建模预测分布的回归模型。虽然只有 EDUCAT 和 MDE 需要插补，但如果其他变量也需要插补，它们将根据变量类型使用默认的回归或判别函数方法进行建模。五次完整 MI 重复的多重插补数据集 c8_imp_fcs 将在完成最终数据管理步骤后用于下一个示例。

在以下数据步骤中，我们创建一个名为 c8_imp_fcs_1 的新数据集，包括男性和新插补 EDUCAT 的四个类别的一系列指示变量。这种方法是使用 CLASS 语句的替代方案，也是向 PROC MIANALYZE 输入分类变量的另一种方式。

```
data c8_imp_fcs_1;
set c8_imp_fcs;
ed1=educat=1;
ed2=educat=2;
ed3=educat=3;
```



ed4=educat=4;
male=(sex=1);
run;

## 8.5 用于 PROC MI ANALYZE 的 PROC SURVEYPHREG 输出数据集

第 8.5 节介绍了使用 PROC SURVEYPHREG 对前一节中插补的 NCS-R 数据拟合设计调整的 Cox 比例风险（PH）模型（Cox 1972）。Cox 模型通常用于生存分析，其中时间按连续尺度测量。该模型使用一个因变量，表示感兴趣事件的时间或审查时间（如果在观察窗口内未发生事件）（Heeringa, West, and Berglund 2010）。

主要分析目标是分析从出生到广泛性焦虑障碍诊断发病或审查年龄的时间，由性别预测并控制教育。在 NCS-R 中，由于对诊断症状发病进行回顾性测量，无症状个体的审查发生在其完成 NCS-R 调查访谈的时间点。我们使用 AGEEVENT 作为因变量，表示 GAD 发病年龄或——如果未诊断出广泛性焦虑障碍——访谈年龄。

PROC SURVEYPHREG 用于使用 Cox 模型方法分析 GAD 发病或审查的生存情况，该方法还通过使用 STRATA、CLUSTER 和 WEIGHT 语句考虑复杂样本设计。因变量语法声明 AGEEVENT*DSM_GAD(5)，表示感兴趣事件的年龄或审查年龄，并带有审查指示符。在此情况下，审查病例被识别为 GAD 诊断指示变量上的值 5 或“No”。

```sas
proc surveyphreg data=c8_imp_fcs_1;
strata str; cluster secu; weight finalp2wt;
model ageevent*dsm_gad(5)=male ed1 ed2 ed3;
ods output parameterestimates=surveyphregest;
by _imputation_;
run;
```

以下 PROC MIANALYZE 语法指定 PARMS= 语句以读入 PROC SURVEYPHREG 生成的参数数据集，并使用 EDF= 选项将使用的自由度设置为 42（NCS-R 复杂样本设计的近似完整数据自由度）。请注意，由于 SEX 和 EDUCAT 的参考类别参数化的指示变量是在 DATA 步骤中创建并直接用于 PROC SURVEYPHREG 模型语句中，因此参数估计输出及随后输入到 PROC MIANALYZE 的形式比将这些变量声明为 CLASS 语句中的类别预测变量的替代方法要简单一些。然而，两种方法都将产生相同的 Cox PH 模型参数估计值。

```sas
proc mianalyze parms=surveyphregest edf=42;
modeleffects male ed1 ed2 ed3;
run;
```

## 输出 8.9：来自 PROC MIANALYZE 的模型信息和参数估计

| | |
|---|---|
| MIANALYZE 过程 | |
| 模型信息 | |
| PARMS 数据集 | WORK.SURVEYPHREGEST |
| 插补数量 | 5 |

| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| male | 0.00001072 | 0.009744 | 0.009746 | 40.128 | 0.000132 | 0.000132 | 0.999974 |
| ed1 | 0.000026 | 0.028063 | 0.028094 | 38.828 | 0.002793 | 0.002426 | 0.994743 |
| ed2 | 0.001129 | 0.011829 | 0.011783 | 39.941 | 0.013295 | 0.013176 | 0.997372 |
| ed3 | 0.000533 | 0.016033 | 0.016072 | 38.065 | 0.039889 | 0.039046 | 0.992251 |

| 参数 | 估计值 | 标准误 | 下限 | 上限 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|---|
| male | -0.561261 | 0.098720 | -0.76076 | -0.36176 | 40.128 | -0.962457 | -0.060086 | 0 | -5.69 | <.0001 |
| ed1 | -0.266756 | 0.169718 | -0.61013 | 0.076654 | 38.232 | -0.297359 | -0.233700 | 0 | -1.57 | 0.1241 |
| ed2 | -0.199316 | 0.108562 | -0.41879 | 0.02015 | 39.541 | -0.208947 | -0.179954 | 0 | -1.84 | 0.0736 |
| ed3 | 0.148490 | 0.129122 | -0.11289 | 0.40987 | 38.055 | 0.116908 | 0.178211 | 0 | 1.15 | 0.2573 |

输出 8.9 包含模型信息，回显读入过程的数据集名称和执行的插补次数：SURVEYPHREGEST 和五次重复。参数估计表包括标准误，这些标准误既在 PROC SURVEYPHREG 中进行了设计调整，又在 PROC MI ANALYZE 中进一步调整了由于插补引起的变异性。根据输出 8.9，在其他条件相同的情况下，与女性相比，男性对 GAD 发病风险有显著的负面影响。

## 8.6 总结

本章提供了 MI 过程步骤 2 中输出数据集准备的几个示例，用于输入到 PROC MIANALYZE。有多种类型的输出数据集可用作 PROC MIANALYZE 的输入，在本章中，我们提供了先前应用中未演示的过程示例。

# 参考文献

Allison, P. D. 2001. 缺失数据（社会科学定量应用）. Thousand Oaks, CA: Sage Publications.

——. 2005. 使用 PROC MI 对分类变量进行插补. SAS 用户组国际会议（SUGI）论文集. 第 30 卷，论文 113-30，1–14.

Amemiya, T. 1985. 高级计量经济学. Cambridge, MA: Harvard University Press.

Andridge, R. R., and R. J. A. Little. 2011. 调查无应答的代理模式混合分析. 官方统计杂志, 27, 2, 153–180.

Barnard, J., and D. B. Rubin. 1999. 多重插补中的小样本自由度. 生物统计学, 86, 948–955.

Bobb, J. F., D. O. Scharfstein, M. J. Daniels, F. S. Collins, and S. N. Kelada. 2011. QTL 映射中缺失表型数据的多重插补. 遗传学与分子生物学统计应用, 10, 1, 1–27.

Bodner, T. E. 2008. 缺失数据插补增加后什么会改善？结构方程建模：多学科期刊 15, 651–675.

Buck, S. F. 1960. 适用于电子计算机的多元数据缺失值估计方法. 皇家统计学会杂志，B 系列（统计方法论）, 22, 2, 302–306.

Carlin, J. B., J. C. Galati, and P. Royston. 2008. 在 Stata 中管理和分析多重插补数据的新框架. Stata 期刊, 8, 1, 49–67.

Carpenter, J. R., and M. G. Kenward. 2013. 多重插补及其应用. Chichester: Wiley.

Cox, D. R. 1972. 回归模型与生命表. 皇家统计学会杂志，B 系列, 20, 187–220, 附讨论.

Enders, C. K. 2001. 用于缺失数据的最大似然算法入门. 结构方程建模：多学科期刊, 8, 1, 128–141.

Fay, R. E. 1996. 插补调查数据分析的替代范式. 美国统计协会杂志, 91, 434, 490–498.

Gelman, A., and D. B. Rubin. 1992. 使用多序列的迭代模拟推断. 统计科学, 7, 4, 457–472.

Gelman, A., J. B. Carlin, H. S. Stern, and D. B. Rubin. 1995. 贝叶斯数据分析. London: Chapman and Hall.

Goodnight, J. H. 1979. SWEEP 算子教程. 美国统计学家, 33, 3, 149–158.

Guex, N., E. Migliavacca, and I. Xenarios. 2010. 多重插补应用于 DREAM3 磷酸蛋白组学挑战：一种获胜策略. PLoS ONE, 5, 1, e8012.

Heckman, J. J. 1976. 截断、样本选择和有限因变量统计模型的共同结构及此类模型的简单估计量. 经济社会计量年鉴, 5, 4, 475–492.

Heeringa, S. G., R. J. A. Little, and T. E. Raghunathan. 2002. 家庭财富粗化调查数据的多元插补. 载于《调查无应答》，R. M. Groves 等编. New York: Wiley.

Heeringa, S. G., B. T. West, and P. A. Berglund. 2010. 应用调查数据分析. London: Chapman and Hall.

Herzog, T. N., and D. B. Rubin. 1983. 使用多重插补处理样本调查中的无应答. 载于《样本调查中的不完整数据，第 2 卷：理论与文献》，W. G. Madow, I. Olkin, and D. B. Rubin 编. New York: Academic Press.

Hosmer, D. W., and S. Lemeshow. 2000. 应用逻辑回归，第 2 版. New York: Wiley.

Kalton, G. 1983. 调查抽样导论. Beverly Hills, CA: Sage.





- Kalton, G., and D. Kasprzyk. 1986. 缺失调查数据的处理. 调查方法学, 12, 1–16.

- Keel Data Set Repository, J. Alcalá-Fdez, A. Fernandez, J. Luengo, J. Derrac, S. García, L. Sánchez, and F. Herrera. 2011. KEEL 数据挖掘软件工具：数据集存储库、算法集成与实验分析框架. 多值逻辑与软计算期刊, 17, 2–3, 255–287.

- Kessler, R. C., P. Berglund, W. T. Chiu, O. Demler, S. Heeringa, E. Hiripi, et al. 2004. 美国共病调查复制（NCS-R）：设计与实地程序. 精神病学研究方法国际期刊, 13, 2, 69–92.

- Kim, J. K. 2007. 回归分数热甲板插补. 韩国统计学会期刊, 36, 423–434.

- Kim, J. K. 2011. 用于缺失数据分析的参数分数插补. 生物计量学, 98, 119–132.

- Kim, J. K., J. M. Brick, W. A. Fuller, and G. Kalton. 2006. 关于调查抽样中多重插补方差估计量的偏差. 皇家统计学会期刊：B系列（统计方法学）, 68, 3, 509–521.

- Kim, J. K., and W. A. Fuller. 2004. 分数热甲板插补. 生物计量学, 91, 559–578.

- Korn, E. L., and B. I. Graubard. 1999. 健康调查分析. 纽约：Wiley.

- Li, K. H., T. E. Raghunathan, and D. B. Rubin. 1991. 基于矩统计量和F参考分布的多重插补数据大样本显著性水平. 美国统计学会期刊, 86, 1065–1073.

- Liang, K. Y., and S. L. Zeger. 1986. 使用广义线性模型的纵向数据分析. 生物计量学, 73, 1, 13–22.

- Little, R. J. A. 1985. 关于选择性偏差模型的说明. 计量经济学, 53, 6, 1469–1474.

- ———. 1988. 带缺失值的多元数据完全随机缺失检验. 美国统计学会期刊, 83, 404, 1198–1202.

- Little, R. J. A., and D. B. Rubin. 2002. 缺失数据的统计分析. 第2版. 纽约：Wiley.

- Madow, W. G., and I. Olkin, eds. 1983. 样本调查中的不完整数据，第3卷：研讨会论文集. 纽约：Academic Press.

- Marchini, J., B. Howie, S. Myers, G. McVean, and P. Donnelly. 2007. 基于基因型插补的全基因组关联研究新多点方法. 自然遗传学, 39, 906–913.

- Rao, J. N. K., and J. Shao. 1992. 热甲板插补下调查数据的刀切法方差估计. 生物计量学, 79, 4, 811–822.

- Raghunathan, T. E., and J. E. Grizzle. 1995. 分割问卷调查设计. 美国统计学会期刊, 90, 429, 54–63.

- Raghunathan, T. E., J. M. Lepkowski, J. Van Hoewyk, and P. Solenberger. 2001. 使用回归模型序列进行多重插补缺失值的多元技术. 调查方法学, 27, 1, 85–95.

- Raghunathan, T. E., P. W. Solenberger, and J. Van Hoewyk. 2002. IVEware：插补与方差估计软件用户指南. 密歇根州安娜堡：密歇根大学社会研究所.

- Reiter, J. P., and T. E. Raghunathan. 2007. 多重插补的多重适应. 美国统计学会期刊, 102, 1462–1471.

- Reiter, J. P., T. E. Raghunathan, and S. K. Kinney. 2006. 缺失数据多重插补中建模抽样设计的重要性. 调查方法学, 32, 2, 143–149.

- Royston, P. 2005. 缺失值的多重插补：ice的更新. Stata期刊, 5, 4, 527–536.

- Rubin, D. B. 1980. 通过多重插补处理样本调查中的无应答. 美国商务部，人口普查局专著.

- Rubin, D. B. 1996. 18多年后的多重插补（附讨论）. 美国统计学会期刊, 91, 473–489.

- ———. 1987. 调查中无应答的多重插补. 纽约：Wiley.

- Rubin, D. B., and N. Schenker. 1986. 来自可忽略无应答的简单随机样本的区间估计多重插补. 美国统计学会期刊, 81, 394, 366–374.

- Sande, I. 1983. 热甲板插补程序. 在《样本调查中的不完整数据，第2卷：理论与书目》中，W. G. Madow, H. Nisselson, and I. Olkin 编. 纽约：Academic Press, 339–349.

- Schafer, J. L. 1996. MIX：混合连续与分类数据的多重插补. S-PLUS软件库. 用S-PLUS和Fortran-77编写. 可在 http://www.stat.psu.edu/~jls/misoftwa.html 获取.

- ———. 1997. 不完整多元数据分析. 伦敦：Chapman & Hall.

- ———. 1999. NORM：正态模型下不完整多元数据的多重插补，第2版. Windows 95/98/NT软件，可从 http://www.stat.psu.edu/~jls/misoftwa.html 获取.

- Schafer, J. L., T. M. Ezzati-Rice, W. Johnson, M. Khare, R. J. A. Little, and D. B. Rubin. 1996. NHANES III多重插补项目. 美国统计学会调查研究方法分会论文集, 696–701.

- Schenker, N., T. E. Raghunathan, P. L. Chiu, D. M. Makuc, G. Y. Zhang, and A. J. Cohen. 2006. 国家健康访谈调查中缺失收入数据的多重插补. 美国统计学会期刊, 101, 924–933.

- Schenker, N., T. E. Raghunathan, and I. Bondarenko. 2010. 通过使用检查式调查信息改进大规模健康调查中自报数据的分析. 医学统计学, 29, 533–545.

- Taylor, L., and X. H. Zhou. 2009. 随机临床试验中治疗不依从和无应答的多重插补方法. 生物计量学, 65, 1, 88–95.

- Thall, P. F., and S. C. Vail. 1990. 过分离纵向计数数据的一些协方差模型. 生物计量学, 46, 3, 657–671.

- Thomas, N., T. E. Raghunathan, N. Schenker, M. J. Katzoff, and C. L. Johnson. 2006. 使用国家健康和营养检查调查数据对矩阵抽样方法的评估. 调查方法学, 32, 2, 217–231.

- van Buuren, S. 2011. 多层数据的多重插补. 在《高级多层分析手册》中，J. J. Hox and J. K. Roberts 编. 纽约：Routledge. 第173–196页.

- van Buuren, S. 2012. 缺失数据的灵活插补. 佛罗里达州博卡拉顿：CRC Press.

- van Buuren, S., H. C. Boshuizen, and D. L. Knook. 1999. 生存分析中缺失血压协变量的多重插补. 医学统计学, 18, 681–694.

- West, B. T., P. Berglund, and S. G. Heeringa. 2008. 对复杂样本调查数据子群分析的更深入审视. Stata期刊, 8, 4, 520–531.

# 索引

### A

algorithms, for multiple imputation of missing values 17–25
Allison, P.D. 40, 83
analysis
comparative 113–120
complete case 4–5, 113–120
of completed data sets 25–26
examples of 7, 8–9†
of longitudinal seizure data 120–128
for subpopulations of complex sample design data sets 57–58
arbitrary missing data patterns
methods for 23–25, 23†
transforming to a monotonic missing data structure 24–25
attributes, of multiple imputation methods 13

### B

bar graphs 43
Barnard, J. 28, 54–55
Bayesian Posterior Simulation methods 23–24
BINOMIAL option 95
Bodner, T.E. 40
bounding 82
Buck, S.F. 11
BY statement
  imputation of classification variables 92, 97
  incorporating complex sample design in MI analysis and inference steps 54
  logistic regression analysis of imputed data sets using SURVEYLOGISTIC procedure 117–118
  MIANALYZE procedure 92, 97
  REG procedure 46
BY_IMPUTATION_ statement 15, 25, 40, 50, 53, 64, 65, 76, 117–118

### C

- case studies 113–128
- chained regressions 25
- CLASS statement
  - complete case analysis using SURVEYLOGISTIC procedure 115–116
  - GLM procedure output data set for use in MIANALYZE procedure 130–131
  - imputation of classification variables 93, 99, 104, 106
  - imputation of continuous variables 68, 73, 85
  - imputation of NCS–R data 136, 137
  - incorporating complex sample design in MI imputation step 52
  - logistic regression analysis of imputed data sets using SURVEYLOGISTIC procedure 117–118
  - MEANS procedure 124
  - MI procedure 38, 92
  - MIXED procedure output data set for use in MIANALYZE procedure 133
  - multiple imputation of missing data 124
  - preparing for multiple imputation 33
  - regression analysis of imputed data sets 126–128
  - SURVEYPHREG procedure output data set for use in MIANALYZE procedure 138
  - using MIANALYZE procedure with logistic regression output 118–119
- classification variables 91–111
- CLUSTER statement
  - complete case analysis using SURVEYLOGISTIC procedure 115–116
  - imputation of classification variables 100
  - SURVEYMEANS procedure 55
  - SURVEYPHREG procedure output data set for use in



- MIANALYZE 过程 137

- 比较分析 113–120
  - 使用缺失数据多重插补的 2006 HRS 比较分析及 113–120
  - 与多重插补分析相比 119–120
  - 使用 SURVEYLOGISTIC 过程 115–116
  - 带加权调整 5
- 完整病例分析
  - 用于解决条目缺失数据 4–5
- 已完成数据集，分析 25–26
- 复杂抽样调查 关于 50–51
  - 子总体的插补和分析 57–58
  - 在 MI 分析和推断步骤中纳入 53–56
  - 在 MI 插补步骤中纳入 51–53
  - 用于分析的多重插补 49–58
- 置信区间 27–28
- CONTENTS 过程 32–34, 36, 37, 38, 41
- 连续变量
  - 具有任意缺失数据模式的插补 60–67, 83–89
  - 具有混合协变量的插补 68–82
  - 多重插补 59–89
- 转换
  - 多条记录数据转单条记录数据 121–123
  - 单条记录数据转多条记录数据 125–126
- COVOUT 选项 66
- Cox 比例风险 (PH) 模型 137–138

## D

- 数据集
  - 另请参见特定主题
  - 分析 25–26
  - 为 MIANALYZE 过程做准备 129–138
- DESCENDING 选项 21
- DETAILS 选项
  - 分类变量插补 93, 94, 97, 104
  - 连续变量插补 75, 85
  - MI 过程 97
- 诊断迹线图 116–117
- 判别函数方法 21–23
- 插补模型的分布假设 17
- DOMAIN 语句
  - MI 重复分析 58
  - 复杂抽样设计数据集子总体的插补和分析 57
  - 连续变量插补 76, 87–88
  - 在 MI 分析和推断步骤中纳入复杂抽样设计 54
  - SURVEYMEANS 过程 68
  - SURVEYREG 过程 88

## E

- EDF= 选项
  - 分类变量插补 97
  - MIANALYZE 过程 68, 75, 97
  - 用于 MIANALYZE 过程的 SURVEYPHREG 过程输出数据集 138
- EM (期望最大化算法) 5–6
- EM 语句，MI 过程 6
- 多重插补数据集的估计 26–28
- 多重插补示例 41–48
- 期望最大化算法 (EM) 5–6

## F

- FCS
  - 另请参见完全条件规范 (FCS) 方法
- 使用具有任意缺失数据模式和混合协变量的分类变量 FCS 判别函数插补
- 使用具有任意缺失数据模式和混合协变量的分类变量 FCS 逻辑回归方法插补 97–103
- FCS LOGISTIC 语句 104
- FCS 语句，MI 过程 38
- FIML (全信息最大似然) 5
- FMI (缺失数据信息比例) 27
- FORMAT 过程 100
- 缺失数据信息比例 (FMI) 27
- FREQ 过程
  - 关于 8t, 40
  - 缺失数据的量和模式 34
  - 针对分类变量 37, 38
  - 分类变量插补 92, 95, 96, 104, 105
- FREQ 语句，MI 过程 52, 55, 56
- FREQ TABLES 过程 38
- 全信息最大似然 (FIML) 5
- 完全条件规范 (FCS) 方法 关于 2–3, 25
  - 与 MCMC/单调方法相比 103–111
  - 使用混合协变量插补 83–89
  - 逻辑回归 21
  - MI 过程 18t
  - 分类变量多重插补 91–92
  - 连续变量多重插补 59
  - 使用具有任意缺失数据模式的缺失数据多重插补 116–117

## G

- 多重插补算法的一般理论 17–18
- GENMOD 过程
  - 关于 8t, 40
  - 插补数据集的回归分析 126–128
  - REPEATED 语句 126–128
- 全基因组关联研究 (GWAS) 49
- GLM 过程
  - 关于 9t, 40
  - 用于 MIANALYZE 过程的 MIXED 过程输出数据集 135
  - 用于 MIANALYZE 过程的输出数据集 130–133
- GWAS (全基因组关联研究) 49

## H

- 健康与退休研究 (HRS-2006) 51, 113–120
- 层次贝叶斯方法 51
- 直方图
  - 生成 42–43
  - 未加权 70–71
- HRS (健康与退休调查) 51, 113–120

## I

- 插补
  - 另请参见分类变量多重插补 93, 97–111
  - 连续变量插补 60–89
  - 纵向癫痫数据插补 120–128
  - 美国职棒大联盟球员薪水插补 130–135
  - 方法 11–12, 18t
  - 使用 FCS 方法的混合协变量插补 83–89
  - NCS-R 数据插补 135–137
  - 复杂抽样设计数据集子总体的插补 57–58
- 插补模型
  - 变量选择 16–17
  - 定义 16–17
  - 分布假设 17
- 插补数据集，回归分析 126–128
- IMPUTE=MONOTONE 语句 108
- 多重插补数据集的推断 26–28
- I 步，在 MCMC 方法中 23–24
- 条目缺失数据 2–6

## J

- 删除重复复制 (JRR) 69
- JKCOEFS 选项，REPWEIGHTS 语句 71
- JRR (删除重复复制) 69

## K

- KEEL (基于进化学习的知识提取) 60
- Kim, J.K. 6
- Kinney, S.K. 51
- 基于进化学习的知识提取 (KEEL) 60

## L

- 线性假设检验 29–30
- 线性回归 19–20
- Little, R.J.A. 2, 4
- 使用具有单调缺失数据模式的分类变量逻辑回归方法插补 92–97
- LOGISTIC 过程 40
- 逻辑回归分析
  - 关于 21
  - 使用 SURVEYLOGISTIC 过程的插补数据集分析 117–118
  - 使用 MIANALYZE 过程 118–119
- 纵向癫痫数据，插补和分析 120–128

## M

- MAR (随机缺失) 4, 76
- 马尔可夫链蒙特卡罗 (MCMC) 方法
  - 关于 2–3, 34
  - 与 FCS 方法相比 103–111
  - 连续变量插补 60–67
  - I 步 23–24
  - MI 过程 16, 18
  - 连续变量多重插补 59–60
  - 矩阵抽样 3
- MAX 选项
  - 分类变量插补 108
  - 连续变量插补 61, 80
  - 美国职棒大联盟球员薪水插补 130
- 最大似然 (ML) 方法 2
- MCAR (完全随机缺失) 4
- MCMC
  - 另请参见马尔可夫链蒙特卡罗 (MCMC) 方法
- MEANS 过程
  - 关于 40
  - CLASS 语句 124
  - 缺失数据多重插补 124
  - NMISS 选项 38
  - 针对数值变量 37
- MEC (医学检查部分) 68
- 条目缺失数据的机制 4
- 医学检查部分 (MEC) 68
- 方法
  - 另请参见特定插补方法
  - 针对任意缺失数据模式 23–25, 23f
  - 针对单调缺失数据模式 19–23, 19f
  - 多重插补 13, 39
- MI 单调 21–23
- MI 过程
  - 关于 1, 40
  - 单调缺失数据多重插补算法 19, 19f
  - CLASS 语句 38, 92
  - 多条记录数据转单条记录数据 123
  - DETAILS 选项 97
  - EM 语句 6
  - 估计 26–28
  - 探索缺失数据 114
  - FCS 语句 38
  - FREQ 语句 52, 55, 56
  - 完全条件规范 (FCS) 方法 18t
  - 复杂抽样设计数据集子总体的插补和分析 57
  - 插补方法 18t
  - 分类变量插补 93, 94, 97, 98, 99, 100, 104, 105, 109
  - 连续变量插补 68–79, 80–82, 85
  - NCS-R 数据插补 136
  - 插补步骤 57–58
  - 在 MI 分析和推断步骤中纳入复杂抽样设计 53
  - 推断 26–28
  - 介绍 12
  - 线性回归 19–20
  - 马尔可夫链蒙特卡罗 (MCMC) 方法 16, 18
  - 可用方法 2–3, 25
  - MNAR 语句 4
  - 模型信息 62
  - 单调缺失数据模式 60–82
    - 多重插补示例 41–48
  - 分类变量多重插补 91–92
  - 缺失数据多重插补 116–117, 123–125
    - 用于多变量推断 28
  - NIMPUTE=0 选项 34, 35–36, 38, 52, 60–61, 114
    - 预测均值匹配 (PMM) 20
  - 倾向得分 23
  - 多重插补重复 30
  - SEED= 选项 85
  - SIMPLE 选项 33–34
  - 标准输出 45




在多重插补步骤中 15

VAR 语句 38, 52

方差信息和参数估计来自 62

WHERE 语句 57–58

MIANALYZE 过程 关于 1, 6, 40
- 合并估计值 77
- 合并估计值与 47
- 创建输出数据集 9t
- EDF= 选项 68, 75, 97
- 估计 26–28, 58, 60
- 癫痫数据探索性分析 121
- 用于...的 GLM 过程输出数据集 130–133
- 分类变量插补 92, 95, 96, 97, 100, 101–102, 106, 107, 110
- 连续变量插补 66, 83, 87, 89
- NCS-R 数据插补 137
- 在多重插补分析和推断步骤中纳入复杂样本设计 53, 54, 55
- 推断 26–28, 58, 60
- 简介 12
- 线性假设 29–30
- 使用 SURVEYLOGISTIC 过程对插补数据集进行逻辑回归分析 117–118
- 用于...的 MIXED 过程输出数据集 133–135
- 在多重插补示例中 41
- 多参数假设检验 29
- 用于多元推断 28
- 为...准备数据集 129–138
- 插补数据集的回归分析 127–128
- BY 语句 92, 97
- 在多重插补步骤中 16
- 用于...的 SURVEYPHREG 过程输出数据集 137–138
- 与逻辑回归输出一起使用 118–119
- 来自...的方差信息和参数估计 48

MIN 选项 61, 80, 108, 130

- 随机缺失 (MAR) 4, 76
- "按设计缺失"抽样 3
- 完全随机缺失 (MCAR) 4
- 缺失数据
  - 另请参见 项目缺失数据
  - 关于 1
  - 数量和模式 34–36
  - 分类变量插补 97–103, 103–111
  - 连续变量插补 60–67, 83–89
- 多重插补 116–117, 123–125
- 非随机缺失 (MNAR) 4
- 混合协变量
  - 带...的分类变量插补 97–103, 103–111
  - 带...的连续变量插补 68–82, 80–82
  - 使用 FCS 方法插补 83–89
- MIXED 过程 9t, 133–135
- ML (最大似然) 方法 2
- MNAR (非随机缺失) 4
- 基于模型，作为多重插补方法的属性 13
- MODELEFFECTS 语句
  - 使用...声明效应 47
  - 用于 MIANALYZE 过程的 GLM 过程输出数据集 132
  - 分类变量插补 106
  - 连续变量插补 66, 77
  - 用于 MIANALYZE 过程的 MIXED 过程输出数据集 134
  - 将 MIANALYZE 过程与逻辑回归输出一起使用 118–119
- MONOTONE LOGISTIC 语句 93
- MONOTONE 方法 18, 19–22, 91–92
- 单调缺失数据模式 关于 3
  - 带...的分类变量插补 92–97
  - 针对...的方法 19–23, 19f
- 将任意缺失数据模式转换为 24–25
- 使用预测均值匹配方法 80–82
- 使用回归和预测均值匹配方法 68–82
- MONOTONE 选项 34
- MONOTONE REGPMM 语句 80
- MONOTONE 回归方法 53
- MONOTONE REGRESSION 语句 73
- MONOTONE 语句 75
- MULT 选项
- 用于 MIANALYZE 过程的 MIXED 过程输出数据集 134
- TEST 语句 134
- "多层"模型 51
- 多重插补
  - 另请参见 插补
  - 另请参见 特定主题
  - 用于解决项目缺失数据 6
  - 算法 17–18
  - 针对...的算法 17–25
  - 缺失数据的数量和模式 34–36
  - 用于复杂样本调查数据分析 49–58
  - 案例研究 113–128
  - 选择要包含在...中的变量 31–34
  - 分类变量的 91–111
  - 使用完整病例分析和...对 2006 HRS 的比较分析 113–120
  - 与完整病例分析相比 119–120
  - 连续变量的 59–89
  - 示例 41–48
  - 方法 13, 39
  - 缺失数据的 116–117, 123–125
  - 过程概述 40–41
  - 规划 31
  - 为...做准备 31–48
  - 用于多元推断的过程 28–30

使用...的原因 12–14
...的重复 30, 39–40
...的步骤 14–16, 15f
变量类型 36–39

作为多重插补方法属性的多个独立重复 13
多参数假设检验 28–29
多条记录数据 将单条记录数据转换为 125–126
转换为单条记录数据 121–123
作为多重插补方法属性的多元 13
多元推断 28–30

## N

国家共病调查-复制 (NCS-R) 51, 135–137

国家健康和营养检查调查 (NHANES) 2009–2010 50–51

国家研究委员会 (NRC) 不完整数据专题小组 11

NCS-R (国家共病调查-复制) 51, 135–137

NHANES (国家健康和营养检查调查) 2009–2010 50–51

NIMpute=0 选项
MI 过程 34, 35–36, 38, 52, 60–61, 114
PRINT 过程 35–36
NMISS 选项 38
NRC (国家研究委员会) 不完整数据专题小组 11

## O

ODS GRAPHICS ON 语句 61

ODS OUTPUT DOMAIN 语句 53, 76–77

ODS OUTPUT 语句
用于 MIANALYZE 过程的 GLM 过程输出数据集 131
分类变量插补 101
连续变量插补 87–88
使用 SURVEYLOGISTIC 过程对插补数据集进行逻辑回归分析 117–118
用于 MIANALYZE 过程的 MIXED 过程输出数据集 133
将 MIANALYZE 过程与逻辑回归输出一起使用 118–119

选项
另请参见 特定选项
ORDER=FREQ 选项 104
OUTEM= 选项，EM 语句 6
OUTTEST 选项 66
OUTWEIGHTS= 选项 57

## P

PARAM=REFERENCE 选项 106

PARAMS= 语句 138

项目缺失数据的模式 2–4

PCOV=FIXED 选项 22

句点 (.) 符号 12

PH (Cox 比例风险) 模型 137–138

PHREG 过程 40

PMM (预测均值匹配) 20, 25, 68–82

泊松回归 126–127

预测均值匹配 (PMM) 20, 25, 68–82

预插补 57

初级抽样单位 (PSUs) 50

PRINT 过程 分类变量插补 97, 100, 101–102, 106
连续变量插补 65, 77
在多重插补分析和推断步骤中纳入复杂样本设计 54
使用 SURVEYLOGISTIC 过程对插补数据集进行逻辑回归分析 117–118

## R

Raghunathan, T.E. 51, 56

Rao, J.N.K. 6

RE 公式 39–40

REG 过程
关于 8t, 40
MI 重复数据集分析 47
估计线性回归模型 64
使用...的线性回归分析 60
列出来自...的估计输出数据集 65–66
BY 语句 46
回归分析
插补数据集的 126–128
使用...的单调缺失数据模式 68–82
REGRESSION 语句 73
Reiter, J.P. 51, 56
REPEATED 语句 126–128
重复，多重插补的 30, 39–40
REPWEIGHTS 语句
MI 重复分析 58
分类变量插补 105
连续变量插补 87
JKCOEFS 选项 71
稳健，作为多重插补方法的属性 13
ROUND 选项 61, 80, 108, 130

ROUND=1 选项 61

Rubin, D.B. 2, 4, 13, 26–27, 27–28, 51, 54–55

## S

Schafer, J.L. 16, 23, 83

Schenker, N.T.E. 51

SEED= 选项
大联盟棒球运动员薪水插补 130
MI 过程 85

"敏感性分析" 40, 56

顺序回归 25

SGPLOT 过程
创建水平条形图 43
生成直方图 42–43
生成无权重直方图 70–71

Shao, J. 6

SIMPLE 选项，MI 过程 33–34

缺失值单次插补 6

单核苷酸多态性 (SNPs) 49

单条记录数据
将多条记录数据转换为 121–123
转换为多条记录数据 125–126

SIPP (收入和计划参与调查) 12

SNPs (单核苷酸多态性) 49

SOLUTION 选项 133

SORT 过程 77

项目缺失数据的来源 2–4

语句
另请参见 特定语句
STDERR 语句 77
随机，作为多重插补方法的属性 13

STRATA 语句
- 使用 SURVEYLOGISTIC 过程的完整病例分析 115–





- 任意缺失数据模式的分类变量插补 100
- SURVEYMEANS过程 55
- SURVEYPHREG过程用于MIANALYZE过程的输出数据集 137
- 应对条目缺失数据的策略 4–6
- 收入和计划参与调查（SIPP） 12
- SURVEY过程 6, 15, 25, 50, 57, 58
- SURVEYFREQ过程 8t, 40, 100, 101
- SURVEYLOGISTIC过程
  - 关于 8t, 40
  - 使用的完整病例分析 115–116
  - 分类变量插补 105, 106, 110
  - 使用的已插补数据集的逻辑回归分析 117–118
- SURVEYMEANS过程
  - 关于 8t
  - CLUSTER语句 55
  - 创建复制权重 71
  - DOMAIN语句 68
  - 生成估计值 76
  - 复杂抽样设计数据集子总体的插补和分析 57
  - 在MI分析和推断步骤中纳入复杂抽样设计 53, 54
  - JRR方差估计 80
  - 输出域数据集列表 77
  - STRATA语句 55
  - WEIGHT语句 55
- SURVEYPHREG过程 9t, 40, 137–138
- SURVEYREG过程
  - 关于 8t, 40
  - DOMAIN语句 88
  - 复杂抽样设计数据集子总体的插补和分析 57

- 使用FCS方法对具有任意缺失数据模式和混合协变量的连续变量插补 87, 88
- VARMETHOD=JK选项 87
- SWEEP算子 24

## T

- TABLES语句BINOMIAL选项 95
- 复杂抽样设计数据集子总体的插补和分析 57
- 分类变量插补 95, 100
- TABULATE过程 95
- TEST语句 MIXED过程用于MIANALYZE过程的输出数据集 133, 134
- MULT选项 134
- TRANSPOSE过程 122

## U

- "最终聚类"样本 50
- 可用性，作为多重插补方法的属性 13

## V

- van Buuren, S. 16
- VAR语句
  - 分类变量插补 93, 99, 104, 108
  - 连续变量插补 71, 85
  - 列出变量 44–45
- MI过程 38, 52
- 变量
  - 为插补模型选择 16–17
  - 选择纳入多重插补 31–34
  - 分类 91–111
  - 连续 60–89
  - 类型 36–39
- VARMETHOD=JK选项
  - 使用FCS方法对具有任意缺失数据模式和混合协变量的连续变量插补 87
  - 复杂抽样设计数据集子总体的MI插补和分析 57
  - PROC语句 58
  - SURVEYREG过程 87
- VBOX语句 43–44

## W

- WEIGHT语句
  - MI重复分析 58
  - 使用SURVEYLOGISTIC过程的完整病例分析 115–116
  - 分类变量插补 100, 105
  - 在MI分析和推断步骤中纳入复杂抽样设计 53
  - SURVEYMEANS过程 55
  - SURVEYPHREG过程用于MIANALYZE过程的输出数据集 137
- WHERE语句
  - 复杂抽样设计数据集子总体的插补和分析 57
  - 分类变量插补 104, 108
  - 连续变量插补 69, 73, 83, 85
  - MI过程 57–58

## 目录

- 1. 关于本书
- 2. 关于作者
- 3. 致谢

### 4. 第1章：缺失数据及分析带缺失值数据的方法简介

- 1.1 简介
- 1.2 条目缺失数据的来源和模式
- 1.3 条目缺失数据机制
- 1.4 应对条目缺失数据的策略回顾
  - 1.4.1 完整病例分析
  - 1.4.2 带加权调整的完整病例分析
  - 1.4.3 全信息最大似然
  - 1.4.4 期望-最大化算法
  - 1.4.5 缺失值单次插补
  - 1.4.6 多重插补
- 1.5 图书章节大纲
- 1.6 分析示例概览

### 5. 第2章：多重插补理论和方法简介

- 2.1 缺失数据多重插补方法的起源与特性
  - 2.1.1 插补方法简史
  - 2.1.2 为什么采用多重插补方法？
  - 2.1.3 多重插补步骤概览
- 2.2 步骤1—定义插补模型
  - 2.2.1 选择要纳入插补模型的变量
  - 2.2.2 插补模型的分布假设
- 2.3 缺失值多重插补算法
  - 2.3.1 多重插补算法的一般理论
  - 2.3.2 单调缺失数据模式的方法
  - 2.3.3 任意缺失数据模式的方法
- 2.4 步骤2—MI已完成数据集的分析
- 2.5 步骤3—多重插补数据集的估计与推断
  - 2.5.1 多重插补—描述统计量和模型参数的估计量与方差
  - 2.5.2 多重插补—置信区间
- 2.6 用于多元推断的MI过程
  - 2.6.1 多参数假设检验
  - 2.6.2 线性假设检验
- 2.7 需要多少次多重插补重复？
- 2.8 总结

### 6. 第3章：多重插补准备

- 3.1 规划插补会话
- 3.2 选择要纳入多重插补的变量
- 3.3 缺失数据的数量和模式
- 3.4 待插补变量的类型
- 3.5 插补方法
- 3.6 插补次数（MI重复次数）
- 3.7 多重插补过程概览
- 3.8 多重插补示例
- 3.9 总结

### 7. 第4章：复杂样本调查数据分析的多重插补 49

- 4.1 多重插补与信息性数据收集设计
- 4.2 复杂样本调查
- 4.3 在MI插补步骤中纳入复杂抽样设计
- 4.4 在MI分析和推断步骤中纳入复杂抽样设计
- 4.5 复杂抽样设计数据集子总体的MI插补与分析
- 4.6 总结

### 8. 第5章：连续变量多重插补

- 5.1 连续变量多重插补简介
- 5.2 任意缺失数据的连续变量插补
- 5.3 使用回归和预测均值匹配方法对具有混合协变量和单调缺失数据模式的连续变量进行插补
  - 5.3.1 使用回归方法对具有混合协变量和单调缺失数据模式的连续变量进行插补
  - 5.3.2 使用预测均值匹配方法对具有混合协变量和单调缺失数据模式的连续变量进行插补
- 5.4 使用FCS方法对具有任意缺失数据模式和混合协变量的连续变量进行插补
  - 5.4.1 使用FCS方法对具有任意缺失数据模式和混合协变量的连续变量进行插补
- 5.5 总结

### 9. 第6章：分类变量多重插补

- 6.1 分类变量多重插补简介
- 6.2 使用逻辑方法对具有单调缺失数据模式的分类变量进行插补
- 6.3 使用FCS判别函数和FCS逻辑回归方法对具有任意缺失数据模式和混合协变量的分类变量进行插补
- 6.4 具有任意缺失数据模式和混合协变量的分类变量插补：FCS与MCMC/单调方法的比较
  - 6.4.1 使用FCS方法对具有混合协变量和任意缺失数据模式的分类变量进行插补
  - 6.4.2 使用多步方法对具有混合协变量和任意缺失数据模式的分类变量进行MCMC/单调和单调逻辑方法插补
- 6.5 总结

### 10. 第7章：多重插补案例研究

- 7.1 多重插补案例研究
- 7.2 使用完整病例分析和缺失数据多重插补对HRS 2006数据进行比较分析
  - 7.2.1 缺失数据探索
  - 7.2.2 使用PROC进行完整病例分析





## SURVEYLOGISTIC

- 3. 7.2.3 使用带诊断迹线图的FCS方法对具有任意缺失数据模式的缺失数据进行多重插补
- 4. 7.2.4 使用PROC SURVEYLOGISTIC对插补数据集进行逻辑回归分析
- 5. 7.2.5 将PROC MI ANALYZE与逻辑回归输出结合使用
- 6. 7.2.6 完整病例分析与多重插补分析的比较

- 3. 7.3 纵向癫痫数据的插补与分析
- 1. 7.3.1 癫痫数据简介
- 2. 7.3.2 癫痫数据的探索性分析
- 3. 7.3.3 从多条记录数据转换为单条记录数据
- 4. 7.3.4 缺失数据的多重插补
- 5. 7.3.5 转换回多条记录数据以分析插补数据集
- 6. 7.3.6 插补数据集的回归分析

- 4. 7.4 小结

## 11. 第8章：为PROC MI ANALYZE准备数据集

- 1. 8.1 为在PROC MI ANALYZE中使用而准备数据集
- 2. 8.2 美国职业棒球大联盟球员薪水的插补
- 1. 8.3.1 用于PROC MI ANALYZE的PROC GLM输出数据集
- 2. 8.3.2 用于PROC MI ANALYZE的PROC MIXED输出数据集
- 3. 8.4 NCS-R数据的插补
- 4. 8.5 用于PROC MI ANALYZE的PROC SURVEYPHREG输出数据集
- 5. 8.6 小结

## 12. 参考文献

## 13. 索引

