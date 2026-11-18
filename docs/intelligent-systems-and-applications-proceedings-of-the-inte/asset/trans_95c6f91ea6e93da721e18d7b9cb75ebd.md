

```
MSE = \frac{\sum m,n [I_1(m,n) - I_2(m,n)]^2}{M*N}
```

```
PSNR = 10 log_{10} [\frac{a^2}{MSE}]
```

使用手机摄像头打印和扫描后，原始 QR Code 消息和嵌入的身份验证消息均幸存。我们随后执行了以下测试，以评估水印在多种攻击类型下的生存能力，从而模拟现实世界活动。“亮度”测试可模拟用户在光线昏暗而非光线充足的房间中扫描 QR Code 的情况，也可模拟用户开启闪光灯扫描 QR Code 的情况，这会导致亮度受到影响。使用 Photoshop 画笔工具，我们在左下角添加了一个涂鸦以模拟“污迹”。如果海报是从 JPG 文件打印的，QR Code 可能会面临畸变，因此需要对水印进行“JPG 压缩”攻击测试。“模糊”测试用于模拟相机抖动、对焦不准或因光圈设置不当导致的模糊。表 2 的测试结果证明，所提出的 QR Code 水印可以抵御上述攻击。

## 表 2. 使用多种攻击方法评估水印的鲁棒性

| 攻击类型 | 结果 |
|---|---|
| [QR Code 图像] 亮度 | edward@edward-56511:~/文档/QRAuth$ python extract.py /home/edward/文档/QRAuth/123456.png ... 输出：蒙特 0.05897108068975 秒 |
| [QR Code 图像] 污迹 | edward@edward-56511:~/文档/QRAuth$ python extract.py /home/edward/文档/QRAuth/123456.png ... 输出：蒙特 0.0617180807140 秒 |
| [QR Code 图像] JPG 压缩 | edward@edward-56511:~/文档/QRAuth$ python extract.py /home/edward/文档/QRAuth/Test/JPEGCompression.jpg ... 输出：蒙特 e.mart100512 秒 |
| [QR Code 图像] 模糊 | edward@edward-56511:~/文档/QRAuth$ python extract.py Test/FieldBlur1.png ... 输出：蒙特 0.863660066132 秒 ... edward@edward-56511:~/文档/QRAuth$ |

## 5 结论与未来工作

通过将传统 QR Code 与水印相结合，可以提高 QR Code 应用的安全性。与直接在传统 QR Code 中嵌入身份验证消息相比，所提出的方法具有以下优势：用户不会感到困惑，不可见水印的隐藏特性有助于避免引起注意，并且该方法具有良好的兼容性。所使用的 DWT 水印方法能够解决打印-扫描问题，其中包括几何畸变、图像噪声以及其他一些畸变和损坏。上述问题可通过使用改进版的 DWT 并结合 QR Code 中原本内置的 ECC [14] [15] [16] 来进一步改进。未来工作还可集成数字证书，以提供更安全的 QR Code 扫描环境；因此，即使隐藏的身份验证信息已被提取并在伪装的 QR Code 中嵌入恶意代码，身份验证机制也应能够发现差异。

致谢：该研究部分得到台湾科学技术部（Ministry of Science and Technology, Taiwan）在编号 MOST 103-2221-E-029-020 的资助下支持。

## 参考文献

- 1. R. Borgaonkar. 蜂窝网络中USSD代码的滥用，第 19-35 页 (2013)
- 2. Woo Bong C., Keon il H., Won Gyu L., Won Hyung P., Tai Myoung C.: 在 Android 手机中使用 QR Code 的服务集标识符 (SSID) 的新漏洞。载于：信息科学与应用 (ICISA)，2011 年国际会议，第 1-6 页。(2011)
- 3. ISO/IEC 18004:2006. 信息技术——自动识别和数据采集技术。条码符号体系，QR 码 (2006)
- 4. Reed I., Solomon, G.: 某些有限域上的多项式代码。工业与应用数学学会期刊 8，第 300-304 页 (1960)
- 5. Wicker, S.B.: Reed-Solomon 码及其应用。IEEE Press (1994)
- 6. Tirkel, A.Z., Rankin, G., Van Schyndel, R., Ho, W., Mee, N., Osborne, C.F.: 电子水印。数字图像计算：技术与应用，第 666-673 页 (1993)
- 7. KuldeepSingh, R., Kamboj, A., Singh, S.: QR 和数据矩阵码的解码鲁棒性性能比较。第二届计算智能与通信网络技术国际会议论文集，第 722-731 页。ACM，纽约，UNK，印度，(2012)
- 8. Cox, I., Miller, M., Bloom, J., Fridrich, J., Kalker, T.: 数字水印与隐写术。Morgan Kaufmann (2007)
- 9. Cheddad, A., Condell, J., Curran, K., Mc Kevitt, P.: 数字图像隐写术：当前方法的调查与分析。信号处理 90，727-752 (2010)
- 10. Yongdhrasph, S., Rungruangsri, S.: 频域中使用不可见水印的 QR 码。载于：ICT 与知识工程 (ICT & Knowledge Engineering)，2011 年第 9 届国际会议，第 47-52 页。(2012)
- 11. Kumar, V., Kumar, D.: 基于 DWT 的图像隐写术性能评估。载于：先进计算会议 (IACC)，2010 年 IEEE 第 2 届国际会议，第 223-228 页。(2010)
- 12. Pramila, A., Keskarnkaus, A., Seppänen, T.: 迈向使用数字水印和手机摄像头的交互式海报。SIViP 6，211-222 (2012)
- 13. Solanki, K., Madhow, U., Manjunath, B.S., Chandrasekaran, S., El-Khalil, I.: 图像中耐打印和扫描的数据隐藏。IEEE 信息取证与安全交易 1，第 464-478 页 (2006)
- 14. Pholsonboon, S., Vongpradhip, S.: 基于复指数函数的抗旋转、缩放和平移数字水印。载于：TENCON 2004。2004 年 IEEE 第 10 区会议，第 307-310 页，第 301 卷。(2004)
- 15. Wu, W.-C., Lin, Z.-W., Wong, W.-T.: 使用数据嵌入技术的 QR 码隐写术应用。载于：Park, J.J., Barolli, L., Xhafa, F., Jeong, H.-Y. (编) 信息技术融合，第 253 卷，第 597-605 页。Springer Netherlands (2013)
- 16. Chin-Ho, C., Wen-Yuan, C., Ching-Ming, T.: 使用 QR-条码的图像隐藏技术。载于：智能信息隐藏与多媒体信号处理，2009 年。IIH-MSP '09。第五届国际会议，第 522-525 页。(2009)

## 堆喷揭示：基于最小长度序列和参数分析的堆喷检测

Pei-Chen Yeh¹, Lee, Hahn-Ming¹,², Hsiao-Rong Tyan³, and Kuo-Ping Wu¹

¹ 计算机科学与信息工程系
国立台湾科技大学，台湾
{m10115025,hhlee,wgb}@mail.ntust.edu.tw
² 信息科学研究所
中央研究院，台湾
³ 信息与计算机工程系
中原基督教大学，台湾
tyan@ice.cycu.edu.tw

**摘要。** 堆喷攻击通过构造恶意 JavaScript，并依赖于浏览器或已安装插件的被利用漏洞来触发。攻击者通常使用混淆技术来制作混淆的恶意 JavaScript，以规避检测机制。在这项工作中，我们提出了一种名为“堆喷揭示”的新系统，该系统基于最小长度序列查找和参数分析。堆喷揭示设计背后的基本观察是结合静态分析和动态分析，以提高检测的准确性和效率。另一方面，最小长度序列关注堆喷的特征，即 NOP-sled。NOP-sled 的操作会生成大量指令。因此，我们捕获这一区别特征进行分析。我们的工作还提出了一种查找最小长度序列并分析其参数的想法。在我们的实验中，我们使用 SVM（支持向量机）作为分类器，结果准确率高达 95.7 %.

**关键词：** 自动下载, 安全, 堆喷, JavaScript, NOP-sled, 序列, 参数分析

### 1 引言

如今，网页服务是互联网上最广泛使用的服务。用户可以通过多种浏览器使用网站提供的服务。因此，浏览器成为用户与网站之间联系的重要媒介。所以，浏览器日益重要。然而，浏览器中的安全漏洞已成为重要的安全问题 [22]。根据欧洲网络与信息安全局（ENISA）2013 年报告，指出了前 15 项威胁，其中

