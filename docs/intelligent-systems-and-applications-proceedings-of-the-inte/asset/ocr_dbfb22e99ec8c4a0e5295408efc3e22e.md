# A Security Assessment Environment and Process Design for Smart Meter Vendor Production Line

Chien-Ting Kuo¹, He-Ming Ruan², Shih-Jen Chen¹, Chin-Laung Lei⁴

¹,² Department of Electrical Engineering, National Taiwan University, No. 1, Sec. 4, Roosevelt Rd., 106 Taipei, Taiwan ³ CyberTrust Technology Institute, Institute for Information Industry, 105 Taipei, Taiwan

{protocols¹, tannhauer²}@facetal.ee.ntu.edu.tw, {ctkuo¹, sjchen³}@iii.org.tw, cllei@ntu.edu.tw⁴

**Abstract.** As the security consciousness rising, information security for the energy infrastructure has become an important issue nowadays. This circumstance makes the security vulnerability discovering in the product line a crucial research domain. In this paper, we proposed a security assessment environment designed to assist smart meter vendors in enhancing the security of their products. We also combine a product development and evaluation process for maintaining the security requirement period to show the feasibility and the benefit of the proposed design.

**Keywords:** Smart meter, Security assessment, Production line

# 1 Introduction

In recent years, Advanced Metering Infrastructure (AMI) system has been deployed broadly both in industry facilities and residential are to gain a more stable, more controllable and more effective power supply. The AMI system is composed of the end-client smart meters, aggregators, the backhaul network, and server group of power support vendors. The smart meters, which are responsible for reporting power consumption and executing control command from power vendor, are positioned outside of the power consumer's local building. The aggregator acts as a bridge between smart meters and power vendors by forwarding data between smart meters and power vendors through the backhaul network.

There are already some researches on AMI security. In 1997, C. Ko proposed a specification-based intrusion detection methodology [1]. Later in 2010, Berthier et al. [2] [3] gave us a clear view of an IDS framework with specification-based technology to protect the AMI system security. In the later years, the major interests of security researchers lie in the power consuming behavior, the data transmission protection, and device authentication.

In the same time, Stephen et al. [4] provided us a archetypal modeling method with the help of attack trees to guide penetration testing on various multi-vendor AMI