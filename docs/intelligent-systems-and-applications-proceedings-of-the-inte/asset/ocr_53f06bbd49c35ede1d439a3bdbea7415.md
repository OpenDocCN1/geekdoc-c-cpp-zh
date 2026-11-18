# Hybrid Intrusion Detection Framework for Advanced Metering Infrastructure

He-Ming Ruan, Gan Wei Yeap, and Chin-Lauung Lei

Department of Electrical Engineering
National Taiwan University
{tannhauser, mavewei}@fractal.ee.ntu.edu.tw, cllei@ntu.edu.tw

Abstract. Smart grid has recently been introduced to provide a smarter power grid with enhanced efficiency and reliability of new energy management via adding sensors and intelligent devices. Using bidirectional communication flow of electricity and information, smart grid builds a fully automated and highly distributed energy delivery network. The advanced metering infrastructure (AMI) is an essential system in the smart grid responsible for measuring, collecting, analyzing usage and metering devices communication either on request or on a schedule. In order to ensure the security and reliability of a modernized electric grid, it is critical to develop an effective attack prevention techniques and intrusion detection systems to protect advanced metering infrastructure. In this paper, we proposed a hybrid-based detection intrusion detection framework combining specification-based and signature-based technologies to handle both known and unknown attacks. Our proposed hybrid IDS framework is also feasible for deploying on resource-limited devices, such as concentrators or smart meters, in AMI.

Keywords: Smart grid, Advance Metering Infrastructure, Security, Intrusion detection system, Specification-based detection.

# 1 Introduction

— The Advanced Metering Infrastructure (AMI), which serves as a key role in Smart Grid, has drawn more and more attention by the possible benefits it will bring. The way it deals with electric power allows the system to provide services such as dynamic pricing, automatic meter reading, on demand energy delivery, and quality of services control. As a result, we will have a more stable power infrastructure in a much more efficient way with the help of the necessary communication and control functionalities provided by this new infrastructure.
However, AMI introduces new security challenges while providing various benefits due to the semi-open nature, improper security mechanisms, and immature hardware designs. The essence of AMI is a vast and distributed sensor system which is tethered by the open Internet and some neighborhood networks (NANs). It implies that anyone on the Internet might find their way to interfere the AMI, especially the Internet service providers (ISPs) who can possibly control partial or all of the connections in an