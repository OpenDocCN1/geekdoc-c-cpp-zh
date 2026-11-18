

图2是零售商的用例图。成功登录系统后，零售商可以执行“上传商品信息”、“查询个人信息”、“查询记录”和“查询我的产品”。“上传商品信息”用例由两个用例进一步扩展，“拍照上传”和“上传照片”，如图2所示。同样，“查询我的商品”用例也由三个用例扩展：“取消商品”、“修改商品信息”和“上架/下架商品”。

![](img/207b1156b3e1975e9436d1783250becc_1931_0.png)

图2. 零售商部分的用例图

## 3.2 活动图

图3是消费者的活动图。该图中有五个主要流程，每个流程与图1中的某个用例一一对应。“搜索”流程列出所有零售商的信息及其商品信息。“发起团购”流程为商品组织在线购买流程。“参与团购”流程适用于愿意加入已有团购的消费者。“查询记录”流程为消费者提供查询其订单信息的功能。

![](img/207b1156b3e1975e9436d1783250becc_1932_0.png)

图3. 消费者部分的活动图

图4是零售商的活动图，采用了五个主要流程：“查询个人信息”、“上传商品信息”、“查询记录”和“查询我的产品”。“查询个人信息”流程允许零售商访问其个人信息并在必要时进行修改。“上传商品信息”流程允许零售商将商品上传到系统，并进一步划分为子流程：如果商品照片已存在，则为“上传照片”；如果照片尚不存在，则为“拍照上传”。“查询记录”流程为零售商提供访问其订单信息的功能。“查询我的产品”流程是零售商在网站上取消、修改和上架/下架其商品的维护机制。

## 3.3 类图

图5和图6分别是消费者和零售商的类图。在图5中，使用简单工厂设计模式来动态确定要使用的适配器。使用该设计模式可提高可维护性并降低类之间的耦合度。

![](img/207b1156b3e1975e9436d1783250becc_1933_0.png)

图5. 消费者部分的类图

![](img/207b1156b3e1975e9436d1783250becc_1934_0.png)

图6. 零售商部分的类图

![](img/207b1156b3e1975e9436d1783250becc_1934_1.png)

图7. 零售商列表快照

![](img/207b1156b3e1975e9436d1783250becc_1934_2.png)

图8. 某零售商的产品列表快照

## 4 结论

本研究提出了一个基于Android的本地在线团购网站。我们提供了所提系统的系统分析和设计细节。该网站为农村地区购买餐食不便的人们提供服务。所提系统的特点简要总结如下：

- 1. 面向本地区设计
- 2. 面向餐食购买设计
- 3. 面向小型购物群体设计
- 4. 适合生活设施不便的农村地区消费者。

## 参考文献

- 1. Wu, H.: 信息与通信技术转型的一些思考。In: IEEE Technology Time Machine Symposium on Technologies beyond 2020, Plenary I: 中国在高科技产业和全球研发中的日益增长的作用. Hong Kong, June 1-3, 2011.
- 2. Zhou, L., Dai, L., Zhang, D.: 在线购物接受模型——在线购物消费者因素的关键调查. Journal of Electronic Commerce Research 8, 41–62 (2007)
- 3. tech-thoughts (由 Sameer Singh 发布): 按国家划分的智能手机市场份额 - 2013年第三季度：Android 在美国以外占据主导地位，Windows Phone 在欧洲增长 [Online] Available: http://www.tech-thoughts.net/2013/11/smartphone-market-share-by-country-q3-2013.html?utm%5Cfm%5Cxp [Accessed on July 27, 2014]
- 4. Wikipedia: 按智能手机渗透率划分的国家列表。[Online]. Available: http://en.wikipedia.org/wiki/List_of_countries_by_smartphone_penetration [Accessed on July 27, 2014].
- 5. Boya, K.: 基于行为分析的在线购物需求动机实证研究。In: 第二届商业计算与全球信息化国际会议 (BCGIN), pp. 225–228. Shanghai, China, Oct. 12-14, 2012. Published by IEEE Xplore Digital Library
- 6. Li, Y.L., Si, H.X., Zhao, X.H.: 新兴经济体在线购物服务质量对客户忠诚度的影响：中国消费者案例。In: 国际服务科学联合会议 (ICJSS), pp. 152-157, Taipei, Taiwan, May 25-27, 2011. Published by IEEE Xplore Digital Library
- 7. Shrestha, R., Aihong, Y.: Android平台安全位置和消息共享系统的设计。In: IEEE计算机科学与自动化工程国际会议 (CSAE) Vol. 1, pp. 117-121, Zhangjiajie, China, May 25-27, 2012. Published by IEEE Xplore Digital Library
- 8. Chen, X.: M-商务价值链和应用模型分析。In: 2009亚太计算智能与工业应用会议 (PACIIA 2009), pp. 337-340, Wuhan, China, Nov. 28-29, 2009. Published by IEEE Xplore Digital Library
- 9. Xie, M., Zhang, J., Zeng, J.: 3G时期的M-商务。管理与服务科学国际会议 (MASS 09), pp. 1-4, Wuhan/Beijing, China, Nov. 28-29, 2009. Published by IEEE Xplore Digital Library
- 10. A. Wessels, A., Purvis, M., Rahman, S.: 移动设备上Web界面的可用性。第八届信息技术：新一代国际会议 (ITNG, 2011), pp. 1066-1067, Las Vegas, USA, April 11-13, 2011
- 11. GOMAJI [Online]. Available: http://www.gomaji.com/Taipei [Accessed on August 2, 2014.]
- 12. GROUPON [Online]. Available: http://www.groupon.com.tw/ [Accessed on August 2, 2014.]
- 13. Hao-Chi-Zhai-Pei-Wang (好吃宅配網) [Online]. Available: https://www.food123.com.tw/ [Accessed on August 7, 2014.]
- 14. Hao-Yu-Wang (好魚網) [Online]. Available: https://www.fish123.com.tw/ [Accessed on August 7, 2014.]
- 15. Sheng-Huo-Shi-Ji (生活市集) [Online]. Available: https://www.buy123.com.tw/ [Accessed on August 7, 2014.]
- 16. Ai-Mei 123 (愛美 123) [Online]. Available: https://www.amy123.com.tw/ [Accessed on August 7, 2014.]

## 面向医疗和生物信息学

本页故意留空

## MRI中的前列腺分割与体积估计

Chuan-Yu Chang¹*, Chuan-Huan Chiu¹, and Yuh-Shyan Tsai²
¹Department of Computer Science and Information Engineering,
National Yunlin University of Science and Technology
²Department of Urology, National Cheng Kung University Hospital
chuanyu@yuntech.edu.tw

摘要. 为了检测前列腺疾病，泌尿科医生通常使用超声图像或磁共振成像（MRI）进行临床诊断。在临床实践中，前列腺区域由泌尿科医生手动勾勒。然而，手动勾勒前列腺边界非常耗时。本文提出了一种MRI中的前列腺分割与体积估计方法。采用主动轮廓模型（ACM）来获取前列腺的初始轮廓。从前列腺提取的四个纹理特征用于训练SVM分类器。然后由训练好的SVM排除非前列腺区域。应用快速凸包来细化前列腺的形状。最终通过一系列分割的前列腺区域估计前列腺体积。所提出的分割方法达到93.7%的高准确率。我们的实验结果表明，所提出的前列腺分割与体积估计方法对帮助泌尿科医生进行临床诊断具有很高的潜力。

关键词：前列腺分割，主动轮廓模型（ACM），支持向量机（SVM）

## 1. 引言

如今，磁共振成像、超声图像和CT图像等医学影像广泛用于临床检查。MR图像的质量高于其他医学图像。尽管MR成像成本高昂，但它具有独特的可视化效果。许多计算机辅助技术已应用于分割乳腺肿块和甲状腺结节[3, 4]。从MR图像中分割前列腺是一个重要问题。然而，经验丰富的泌尿科医生手动勾勒前列腺边界非常耗时。最近，许多研究已被提出用于分割前列腺[5][6]。Mahapatra等人提出了一种用于分割前列腺的机器学习技术[5]。Ghose等人提出了一种用于分类前列腺的期望最大化（EM）模型[6]。主动外观模型（AAM）是一种用于匹配对象形状统计模型的计算机视觉算法[7]。Xin等人应用变形模型来寻找前列腺形状的椭圆[8]。该椭圆与水平集一起用作初始轮廓，以勾勒前列腺边界。

