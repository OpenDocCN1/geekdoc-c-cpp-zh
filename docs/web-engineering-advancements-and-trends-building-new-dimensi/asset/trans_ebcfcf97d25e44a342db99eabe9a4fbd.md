

- 8. 通过从备份数据存储更新记录，将主数据恢复到原始值。
- 9. 中间件解决方案返回新生成的用户特定地图的地图图像（或 URL）。

与 GetFeatures 或 GetMap 请求相比，发出的土地类型更改请求涉及多个步骤。中间件执行的额外步骤是步骤 3 和 4，在将主数据内容与用户数据内容切换之前更新用户表以反映多边形值的变化。用户所做的更改反映在其各自的数据表中，因此可以跟踪更改。我们注意到，对 changeLandType 请求的响应是一个地图图像响应，显示反映地图上更改土地类型的可视化地图（参见图 6）。

图 5 说明了用户执行土地用途更改时的操作序列。序列如下：

- 1. 操作始于客户端发送到 Web 服务器的请求（图中未显示）。
- 2. 中间件接收请求，然后更新特定用户的数据。
- 3. 然后它将主数据（仅备份所需的数据量）备份到备份数据存储中。
- 4. 中间件随后使用用户特定数据更新空间图层。
- 5. 然后中间件在将请求转换为 Web 地图服务器可理解的格式后，将地图请求转发到 Web 地图服务器。在我们的案例中，ArcXML 是与 ArcIMS 通信的语言。
- 6. Web 地图服务器查询数据存储以检索生成地图所需的数据。
- 7. 返回的记录由当前用户的数据组成。
- 8. 使用更新后的（当前用户的）数据生成地图图像，并将地图图像返回到中间件解决方案。
- 9. 通过从备份数据存储更新记录，将主数据恢复到原始值。
- 10. 中间件解决方案返回新生成的用户特定地图的地图图像（或 URL）。

## 结论

本文介绍了一种基于 Web 服务的地理空间资源集成方案的概念性和原型实现。由于 Web 服务避免了紧密耦合分布式对象技术的问题，并通过 Web 公开应用程序编程接口，因此它为分布式资源共享和协作环境规划带来了希望。通过封装和动态集成来自多个来源的远程地理处理服务，可以使用 XML 和 SOAP 等互操作标准开发一种涌现式协作系统（Chang & Park, 2006）。我们介绍了用于环境规划的基于 Web 服务的协作建模应用程序架构。原型系统基于将 OGC 兼容的 GIS 服务转换为 Web 服务，以实现灵活协作。原型架构提供了将不同的空间数据处理服务集成到有意义的组合中的功能，以执行复杂的探索性分析，例如评估个人决策者选择的环境后果及其产生的集体行为。该架构的显著优势在于它提供了一种自描述服务的手段，最终用户（任何 WMS/WPS 客户端）可以调用一组服务（例如，空间地图的目录服务）。具体来说，系统利用 OGC 的 GetCapabilities、GetMap 和 GetFeatureInfo 从现有空间数据图层创建用户特定的“即时”地图图层。组合 GIS 组件允许开发协作应用程序（例如，动态用户特定规划剖面以及制图可视化和渲染的定制）。在协作决策方面，额外的优势在于基于社区的地理空间词汇及相应的建模语义可以有效地传达（例如，可以以图形方式模拟用户决策的后果，以估算个人决策导致的年度污染负荷）。每个用户的规划剖面最终可以进行比较以供进一步修改。这里倡导的协作模型旨在存档关于可视化和谈判的不同意见。我们还注意到，在将 GIservices 封装为 SOAP API 之前，需要通用的地理处理模型形式主义来将模型与特定领域的应用程序链接起来。对空间数据组件和过程模型的正式描述将允许异构系统之间更好的互操作。GEO-ELCA 的未来扩展将包括一个基于本体的语义层，用于与地理处理服务进行高级别通信。

## 参考文献

- Al-Kodmany, K. (2000). 在社区规划中使用基于 Web 的技术和地理信息系统. Journal of Urban Technology, 7, 1–30. doi:10.1080/713684108

- Alonso, G. (2004). Web 服务：概念、架构与应用. Berlin: Springer.

- Anderson, G., & Moreno-Sanchez, R. (2003). 围绕开放规范和开源软件构建基于 Web 的空间信息解决方案. Transactions in GIS, 7(4), 447–466. doi:10.1111/1467-9671.00158

- Angelides, M., & Angelides, M. C. (2000). 通过互联网使用多媒体数据库信息系统来增强处理建筑遗产的规划过程. International Journal of Information Management, 20, 349–367. doi:10.1016/S0268-4012(00)00028-1

- Armstrong, M. (1994). 基于 GIS 的群决策支持系统开发的需求. Journal of the American Society for Information Science, 45(9), 669–677. doi:10.1002/(SICI)1097-4571(199410)45:9<669::AID-ASI4>3.0.CO;2-P

- Balram, S., & Dragicevic, S. (2006). 使用软系统理论、UML 和面向对象设计建模协作 GIS 过程. Transactions in GIS, 10(2), 199–218. doi:10.1111/j.1467-9671.2006.00253.x

- Balram, S., Dragicevic, S., & Meredith, T. (2003). 使用基于 GIS 的协作空间德尔菲方法实现利益相关者参与的有效性. Journal of Environmental Assessment Policy and Management, 5(3), 365–339. doi:10.1142/S1464333203001413

- Chang, Y.-S., & Park, H.-D. (2006). 基于 XML Web 服务的 Internet GIS 应用开发模型. International Journal of Geographical Information Science, 20(4), 371–399. doi:10.1080/13658810600607857

- Chatterjee, S., & Webber, J. (2004). 开发企业 Web 服务：架构师指南. Upper Saddle River, NJ: Prentice Hall PTR.

- Egenhofer, M., & Herring, J. R. (1991). GIS 的高级空间数据结构. In D. J. Maguire, M. F. Goodchild & D. W. Rhind (Eds.), Geographical information systems: principles and applications (Vol. 1, pp. 227–237). London: Longman Scientific Publications.

- Eldrandaly, K. A. (2006). 用于在 ArcGIS 中选择合适地图投影的基于 COM 的专家系统. Expert Systems with Applications, 31(1), 94–100. doi:10.1016/j.eswa.2005.09.008

- EPA. (2007). 棕地清理与再开发. 2007 年 1 月检索，来自 http://www.epa.gov/brownfields/

- Goodchild, M. F., Hanning, R., & Wise, S. (1992). 集成 GIS 和空间数据分析：问题与可能性. International Journal of Geographical Information Systems, 6(5), 407–423. doi:10.1080/02693799208901923

- Hu, S. (1999). 利用大沼泽地植被数据库的集成多媒体方法. Photogrammetric Engineering and Remote Sensing, 65(2), 193–198.

- Huse, S. M. (1995). GRASSLinks：用于环境规划的空间信息访问新模型. 检索自 http://www.regis.berkeley.edu/su/phd/

- Jankowski, P., & Nyerges, T. (2001). 用于群决策的地理信息系统：迈向参与式地理信息科学. New York: Taylor and Francis.

- Jones, M., & Taylor, G. (2004). 农场决策支持系统的数据集成问题. Transactions in GIS, 8(4), 459–477. doi:10.1111/j.1467-9671.2004.00196.x

- Kingston, R., Carver, S., Evans, A., & Turton, I. (2000). 基于 Web 的公众参与地理信息系统：地方环境决策的辅助工具. Computers, Environment and Urban Systems, 24(2), 109–125. doi:10.1016/S0198-9715(99)00049-6

- MacEachren, A. M. (2001). 制图与 GIS：扩展协作工具以支持虚拟团队. Progress in Human Geography, 25, 431–444. doi:10.1191/030913201680191763

- MacEachren, A. M., Pike, W., Yu, C., Brewer, I., Gahegan, M., & Weaver, S. D. (2006). 构建地理协作实验室：支持人类-环境区域观测站（HERO）协作科学活动. Computers, Environment and Urban Systems, 30(2), 201–225. doi:10.1016/j.compenvurbsys.2005.10.005

- MapInfo. (2007). miAware2.0 文档库. 2007 年 5 月检索，来自 http://reference.mapinfo.com/common/docs/mapxtend-dev-web-none-eng/

- MapServer. (2007). MapServer. 2007 年 5 月检索，来自 http://mapserver.gis.umn.edu/

- Nyerges, T., & Jankowski, P. (2001). 用于群决策的地理信息系统. London: Taylor & Francis.

- OGC. (2007). OpenGIS. 地理标记语言（GML）实现规范. 2007 年 5 月检索，来自 http://opengis.net/gml/

- OGC. Web 地图服务接口（编号 03-109r1）: OGC.

- Peng, Z.-R., & Tsou, M.-H. (2003). Internet GIS：面向互联网和无线网络的分布式地理信息服务. Wiley.

- Peng, Z.-R., & Zhang, C. (2004). 地理标记语言（GML）、可缩放矢量图形（SVG）和 Web 要素服务（WFS）规范在 Internet 地理信息系统（GIS）开发中的作用. Journal of Geographical Systems, 6(2), 95–116. doi:10.1007/s10109-004-0129-0

- Putz, S. (1994). 使用万维网超文本的交互式信息服务. 2006 年检索，来自 http://www2.parc.com/istl/projects/www94/mapviewer.html

