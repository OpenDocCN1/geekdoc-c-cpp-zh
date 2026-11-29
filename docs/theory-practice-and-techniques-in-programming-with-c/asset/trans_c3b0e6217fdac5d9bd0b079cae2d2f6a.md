

## SUMMARY

- ANSI C 标准将这些 I/O 函数形式化为标准 I/O 包 (stdio.h)。C++ 继续这种方法，并在 iostream 和 fstream 等库中形式化 I/O。

- 流作为程序与实际 I/O 设备之间的中介，以这种方式使程序员无需处理实际设备。

- istream 类为每种 C++ 基本类型（char、unsigned char、signed char、short、unsigned short、int、unsigned int、long、unsigned long、long long (C++11)、unsigned long long (C++11)、float、double 和 long double）重载了提取 `>>` 运算符。

- 重要的是，您在计算机上存储的永久数据对象（文档、游戏、可执行程序、源代码等）均以文件形式存储。

- 文本文件中的字符通常按顺序访问，程序从文件开头开始，按顺序从头到尾读取或写入字符。

## KNOWLEDGE CHECK

- 以下哪个类包含用于写入文件的方法？a. Filestream b. FileInputStream c. BufferedOutputStream d. FileBufferStream

- 当指定用于写入的文件未找到时，会抛出以下哪个异常？a. IOException b. FileException c. FileNotFoundException d. FileInputException

- 以下哪些方法用于从文件读取？a. get() b. read() c. scan() d. readFileInput()

## PRACTICE

- 4. 如果遇到文件末尾 (EOF)，read() 方法返回以下哪个值？
  - a. 0
  - b. 1
  - c. -1
  - d. Null

- 5. 以下哪个异常由 close() 和 read() 方法抛出？
  - a. IOException
  - b. FileException
  - c. FileNotFoundException
  - d. FileInputOutputException

- 6. 以下哪个方法用于向文件写入 write()？
  - a. put()
  - b. putFile()
  - c. write()
  - d. writeFile()

## REVIEW QUESTIONS

- 1. 解释输入/输出文件。
- 2. 定义 C++ 输入/输出头文件。
- 3. 关于模板和类编写简短说明。
- 4. 描述标准 I/O 和文件流。
- 5. 讨论格式化流输出和输入。

## Check Your Result

1. (b)   2. (c)   3. (b)   4. (c)   5. (a)   6. (c)

## REFERENCES

- 1. Andrikopoulos AA, Brox JA, Georgakopoulos TA: 农产品短期支出和价格弹性：以希腊 1951–1983 年为例。Eur Rev Agric Econ 1987, 14: 335–346. 10.1093/erae/14.3.335
- 2. Atakhanova Z, Howie P: 哈萨克斯坦的电力需求。Energy Policy 2007, 35: 3729–3743. 10.1016/j.enpol.2007.01.005
- 3. Bentzen J, Engsted T: 能源需求中的短期和长期弹性：协整方法。Energy Econ 1993, 15: 9–16. 10.1016/0140-9883(93)90037-R
- 4. Bernstein MA, Griffin J (2006) 能源需求价格弹性的地区差异。国家可再生能源实验室。可通过 DIALOG 获取。http://www.nrel.gov/docs/fy06osti/39512.pdf。访问日期 2012 年 8 月 25 日。
- 5. Bohi DR: 能源价格冲击的宏观经济影响。Resour Energy 1991, 13: 145–162. 10.1016/0165-0572(91)90012-R
- 6. Burniaux J-M, Martin JP, Oliveira-Martins J (1992) 能源市场现有扭曲对降低 CO2 排放政策成本的影响：来自 GREEN 的证据。可通过 DIALOG 获取。http://www.oecd.org/eco/productivityandlongtermgrowth/35044850.pdf。访问日期 2012 年 8 月 25 日。
- 7. Burniaux J-M, Chateau J, Dellink R, Duval R, Jamet S (2009) 气候变化减缓的经济学：如何以具成本效益的方式构建必要的全球行动？可通过 DIALOG 获取。http://www.oecd.org/officialdocuments/displaydocumentpdf/?cote=ECO/WKP%282009%2942&doclanguage=en。访问日期 2012 年 8 月 25 日。
- 8. Choi J, Bakshi BR, Haab T: 碳价对美国经济部门、资源使用和排放的影响：投入产出法。Energy Policy 2010, 38: 3527–3536. 10.1016/j.enpol.2010.02.029
- 9. Cohn SM: 居住和商业部门的燃料选择与总体能源需求。Energy 1980, 5: 1203–1212. 10.1016/0360-5442(80)90062-6
- 10. Clarete RL, Roumasset JA: CGE 模型与发展政策分析：问题、陷阱与挑战。Am J Agric Econ 1986, 68: 1212–1216. 10.2307/1241877
- 11. Corden M: 保护成本的计算。Econ Rec 1957, 33: 29–51. 10.1111/j.1475-4932.1957.tb01273.x
- 12. Dodonov B, Opitz P, Pfaffenberger W: 乌克兰电价上涨在多大程度上伤害了穷人？Energy Policy 2004, 32: 855–863. 10.1016/S0301-4215(03)00012-0
- 13. EBRD (2011) 乌克兰住宅部门：法律、监管、制度、技术和财务考虑因素。可通过 DIALOG 获取。http://www.teplydim.com.ua/static/storage/files/files/Market_Assessment_Report_Final_Eng_Sep-2011.pdf。访问日期 2013 年 8 月 21 日。
- 14. Ellis J (2010) 化石燃料补贴改革的影响：建模和实证研究综述。全球补贴倡议。可通过 DIALOG 获取。http://www.globalsubsidies.org/files/assets/effects_fls.pdf。访问日期 2012 年 8 月 25 日。
- 15. 欧洲能源门户 (2010) 家庭电力和天然气价格。http://www.energy.eu。访问日期 2010 年 7 月 30 日。
- 16. Fankhauser S, Tepic S: 贫困消费者能否支付能源和水费？过渡国家的可负担性分析。Energy Policy 2007, 35: 1038–1049. 10.1016/j.enpol.2006.02.003
- 17. Fankhauser S, Rodionova Y, Falcetti E: 乌克兰的公用事业付款：可负担性、补贴和拖欠。Energy Policy 2008, 36: 4168–4177. 10.1016/j.enpol.2008.06.031
- 18. Feng K, Hubacek K, Guan D, Contestabile M, Minx J, Barrett J: 气候变化税收的分配效应：以英国为例。Environ Sci Technol 2010, 44: 3670–3676. 10.1021/es902974g
- 19. Flanagan M, Schaechter A, Chelsky J, Gonzalez M, Halikias I, Ribakova E (2007) 乌克兰：选定议题。国际货币基金组织。可通过 DIALOG 获取。http://www.imf.org/external/pubs/ft/scr/2007/cr0747.pdf。访问日期 2012 年 8 月 25 日。
- 20. Gangopadhyay S, Ramaswami B, Wadhwa W: 降低印度家庭燃料补贴：这将如何影响穷人？Energy Policy 2005, 33: 2326–2336. 10.1016/j.enpol.2004.04.024
- 21. Ginsburgh V, Keyzer M: 应用一般均衡模型的结构。MIT Press, 剑桥；1997。
- 22. Ho MS, Morgenstern R, Shih J (2008) 碳定价政策对美国工业的影响。未来资源组织。可通过 DIALOG 获取。http://www.rff.org/rff/documents/rff-dp-08-37.pdf。访问日期 2012 年 8 月 25 日。
- 23. IEA: 世界能源展望洞察：审视能源补贴，价格定得合理。OECD 出版社，巴黎；1999。
- 24. IEA: 高油价对全球经济影响的分析。OECD 出版社，巴黎；2004。
- 25. IEA: 世界能源展望。OECD 出版社，巴黎；2006。
- 26. IEA: 乌克兰：能源政策评审。OECD 出版社，巴黎；2006。
- 27. IEA: 世界能源展望。OECD 出版社，巴黎；2008。
- 28. IEA: 世界关键能源统计。OECD 出版社，巴黎；2011。
- 29. IEA (2011b) 化石燃料补贴数据库。www.iea.org/subsidy/index.html。访问日期 2012 年 8 月 25 日。
- 30. IEA: 乌克兰 2012：IEA 成员国以外的能源政策。IEA 出版社，巴黎；2012。
- 31. IER (2006) 天然气价格冲击的宏观经济影响。可通过 DIALOG 获取。http://www.ier.com.ua/files/publications/Policy_papers/German_advisory_group/2006/V5_eng.pdf。访问日期 2012 年 8 月 25 日。
- 32. IER (2007) 能源价格冲击与市场改革：定量评估。可通过 DIALOG 获取。http://www.beratergruppe-ukraine.de/download/Beraterpapiere/2007/w3_en_Pavel_Energy%20price%20shocks.pdf。访问日期 2012 年 8 月 25 日。
- 33. ILO: 消费者价格指数手册：理论与实践。国际劳工组织，日内瓦；2004。
- 34. Kebede B: 城市埃塞俄比亚的能源补贴与成本：煤油和电力的案例。Renew Energy 2006, 31: 2140–2151. 10.1016/j.renene.2005.10.005
- 35. Kerkhof AC, Moll HC, Drissen E, Wilting HC: 多种温室气体征税及其对收入分配的影响：荷兰案例研究。Ecol Econ 2008, 67: 318–326. 10.1016/j.ecolecon.2007.12.015
- 36. Koplov D (2009) 使用价差法衡量能源补贴：它遗漏了什么？可持续发展国际研究所。可通过 DIALOG 获取。http://www.iisd.org/pdf/2009/bali_2_copenhagen_ff_subsidies_pricegap.pdf。访问日期 2012 年 8 月 25 日。
- 37. Lampietti J, Meyer A (2002) 应对寒冷：东欧和中亚城市贫困人口的取暖策略。技术文件 529，世界银行，华盛顿特区
- 38. Lampietti J, Kolb A, Gulyani S, Avensyan V (2001) 公用事业定价与穷人：亚美尼亚的经验教训。技术文件 497，世界银行，华盛顿特区
- 39. Lardie S, Mignon V: 油价对欧洲国家 GDP 的影响：基于非对称协整的实证研究。Energy Policy 2006, 34: 3910–3915. 10.1016/j.enpol.2005.09.019
- 40. Larsen B, Shah A (1992) 世界能源补贴与全球碳排放。研究论文 1002，世界银行。可通过 DIALOG 获取。http://info.worldbank.org/etools/docs/library/206933/WorldFossilFuelSubsidiesandGlobalCarbonEmissions.pdf。访问日期 2012 年 8 月 25 日。
- 41. Legeida N (2001) 乌克兰的隐性补贴：估计、发展及政策含义。经济研究与政策咨询研究所。可通过 DIALOG 获取。http://www.ier.com.ua/files/publications/WP/2001/Wp10_eng.pdf。访问日期 2012 年 8 月 25 日。
- 42. Lin B, Jiang Z: 中国能源补贴估计及能源补贴改革的影响。Energy Econ 2011, 33: 273–283. 10.1016/j.eneco.2010.07.005
- 43. Lovei L, Gurenko E, Haney M, O'Keefe P, Shkaratan M: 为穷人维持公用事业服务：中东欧及前苏联国家的政策与实践。世界银行，华盛顿；2000。
- 44. Miller RE, Blair PD: 投入产出分析：基础与扩展。第 2 版

