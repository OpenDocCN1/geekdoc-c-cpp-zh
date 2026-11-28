
Chapter 4 provides an overview of approaches that can be used within a network to reduce its cost of operation. Techniques discussed in this chapter include infrastructure sharing, application of consolidation technologies like Cloud, and concepts like network function virtualization.

Chapter 5 combines ideas from Chapters 3 and 4 and applies them to the specific case of radio access network. Both technical and nontechnical approaches that can be applicable to radio access networks are considered. Technical approaches include upgrading the network infrastructure and augmenting the network bandwidth, traffic offload, rate control, and service differentiation. Nontechnical approaches include different pricing plans, incentives against bandwidth hogs, and prompting users to switch over to Wi-Fi networks when appropriate.

Chapter 6 combines ideas from Chapters 3 and 4 and applies them to the specific case of radio backhaul network, one portion of the network operated by a mobile network operator. The chapter looks at both technical approaches as well as nontechnical approaches to reduce cost of operations and reduce the bandwidth transferred on this part of the network.

The next three chapters discuss some of the new services that can be used by a mobile network operator to obtain more money from data flowing over its networks. Chapter 7 focuses on new data-oriented services that a mobile network operator can offer to its current subscribers, while Chapter 8 provides an overview of some services that a mobile network operator can offer to enterprises or its business customers. Chapter 9 discusses some of the new services a mobile network operator can offer to application service providers that provide over-the-top services. Although application service providers and mobile network operators often have a competitive relationship, a variety of data-oriented services can be offered by a mobile network operator to application service providers benefiting both of them.

Chapter 10 provides an overview of mobile applications and discusses some of the challenges associated with the development of mobile applications. Some of these challenges are standard software development challenges associated with developing software on a diverse number of platforms, while other challenges are unique to a mobile development environment.

Chapter 11 looks at the issue of power efficiency in mobile applications. Starting from a simple model consisting of three abstractions of resources, resource managers and resource consumers, the chapter examines how resource consumers can operate so as to reduce power consumption of the different resources. The chapter also provides a set of best practices that can help in writing power-efficient applications.

Chapter 12 explores the issue of developing bandwidth-efficient mobile applications. It presents a set of techniques that can be used to make applications more bandwidth efficient and a set of best practices that can help in writing bandwidth-efficient applications.

Chapter 13 examines the issues of mobile device growth and adoption among enterprises. Enterprises face challenges associated with data security, enabling mobile access to existing applications, and mobile device management. This chapter discusses some of those challenges and the various techniques available to the enterprise to address those challenges.

Chapter 14, the final chapter in the book, looks at some of the topics that are related to the issue of mobile data growth, but not directly associated with it. These topics include Machine-2-Machine communications, the Internet of Things, the transformation in business processes that can be brought about using mobile applications, and applications such as participatory sensing.

## ABOUT THE AUTHORS

Dinesh Chandra Verma, Fellow IEEE, is an IBM Fellow and Department Group Manager of the IT & Wireless Convergence area at IBM T.J. Watson Research Center, Hawthorne, New York. He received his doctorate in Computer Networking from the University of California Berkeley in 1992, bachelors in Computer Science from the Indian Institute of Technology, Kanpur, India, in 1987, and Masters in Management of Technology from Polytechnic University, Brooklyn, NY, in 1998. He has served in various program committees, IEEE technical committees, and editorial boards and has managed international multi-institutional government programs. His research interests include topics in wireless networks, network management, distributed computing, and autonomic systems. He holds over 50 U.S. patents related to computer networks and has authored over 100 papers and 9 books in the area.

Paridhi Verma is a marketing manager at IBM. She has 10 years of experience working at IBM Research as a network and security software engineer where she designed and implemented secure electronic commerce systems. She has several years of experience in developing strategic messaging and client value proposition for different industries working as a marketing and communications manager. She has a Master of Science in Electrical Engineering from NYU Poly and holds a patent and a publication for the Internet emergency alert system she designed while at research. She has also authored several books for children, which can be found at chandabooks.com.

## SECTION 1

## INTRODUCTION AND GENERAL OBSERVATIONS

## TECHNOLOGIES SUPPORTING MOBILE DATA

### 1.1 INTRODUCTION

The popularity of mobile devices is growing exponentially, and the number of such devices deployed worldwide is rising rapidly. These devices come in many forms such as Smartphones, Personal Digital Assistants, and tablets. Another important category of mobile devices are laptops where the use of network interfaces that support mobile wireless data, either via cellular data networks or through Wi-Fi, is commonplace.

The increase in number of mobile devices has led to the development of many new applications targeted at both businesses and consumers. The count of such applications runs into several hundreds of thousands for any of the popular mobile device platforms. Some of these applications require very little network data exchange but some, for example, applications which allow a user to watch streaming video on the mobile device can use up a tremendous amount of data in a very short amount of time.

As a result, the amount of data that is sent over the mobile cellular networks keeps on increasing steadily. The amount of data growth in mobile networks is tracked by various organizations. Studies conducted by several companies [1,2] indicate that mobile data growth has approximately been tripling every year since 2009. A significant growth in the data came from the transmission of video on the network, which accounts for more than half of the total mobile data. Furthermore, predictions made by both these studies, as well as other studies, show no signs of slowing down of this trend of mobile data growth.

The bandwidth demands from all of the mobile applications that exist currently and will be developed in the future will likely exceed the network capacity that can be offered by the currently deployed wireless cellular networks. This mismatch in capacity can be handled in a variety of ways, and the different techniques that can be used to solve the capacity mismatch are the subject of this book.

In an ideal world, one would simply upgrade the network infrastructure so that all of the challenges associated with limited bandwidth disappeared. In real life, this simple solution comes with an enormous price tag. There are several constituencies with some vested interest in mobile data communications, for example, mobile device users, mobile network operators, mobile application developers, enterprises using mobile computing applications. Each of these constituencies would like the bulk of cost required for bandwidth upgrade to be borne by some other constituency. The actions to address the capacity mismatch that are within the control of each constituency are also different. An introduction to the various constituencies in the mobile ecosystem and the implications of mobile data growth on each of the constituencies is provided in Chapter 2 of this book.

Approaches that can be used to address mobile data growth have technical complexities in addition to the ecosystem complexities. Mobile data communications are at the intersection of three different, though related, technical fields, namely (i) mobile applications, (ii) Internet, and (iii) cellular networks. Approaches to address mobile data growth need to span three technical areas, which is more complex than any approach that could be addressed within one single technical area.

The relationship and interaction between these three areas can be understood by a reference to Figure 1.1. The figure shows a high-level layout

![](img/27b3f610e1958de426c5be20e4e28c83_25_0.png)

FIGURE 1.1 Mobile applications data communication infrastructure.
