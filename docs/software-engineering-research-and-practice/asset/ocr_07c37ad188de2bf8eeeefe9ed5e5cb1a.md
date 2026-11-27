# # Security Evaluation Using Software Diversity Measurement: An Ecological Approach

Yong Wang
Dept. of Computer Science
Alcorn State University
Lorman, MS 39096, USA
email ywang@alcorn.edu

Qiang Duan
Information Science & Technology
The Pennsylvania State University
Abington, PA 19001, USA
email qduan@psu.edu

Dick Simmons
Dept. of Computer Science
Texas A&M University
College Station, Texas 77843, USA
email simmons@cse.tamu.edu

# Abstract

Security evaluation for software ecosystems, which consist of various software systems interacting with each other through networks, is an important and challenging research problem. Previous study has shown the relationship between diversity and security of a software ecosystem; therefore, quantitative measurement for diversity level of software systems provides a useful tool for security evaluation. Inspired by the similarity between software ecosystems and ecological systems, in this paper we apply the Shannon-Wiener index, a typical method used in Biology for diversity measurement, in software systems to develop a quantitative method for measuring software system diversity. Using this method we evaluated the diversity levels of some important software systems in the Internet-based information infrastructure and discovered that most of the measured systems have a low diversity level, which implies potential weakness in these systems to resist security threats that may spread over the Internet. One exception we found is the operating systems for Internet servers, which currently have a fairly high diversity level. In addition, our analysis shows that the diversity level of Internet server OS has increased in the past two years, which is very encouraging for enhancing security of Internet-based computing systems.

# Keywords

Software, diversity, security evaluation, ecological approach

Full/Regular Research Paper

# 1.INTRODUCTION

With rapid development of information and networking technologies, various software systems are interconnected through computer networks; thus forming a complex software ecosystem in which performance of each individual software system is strongly influenced by various other systems. Compared to isolated software, such a networked software ecosystem faces more security challenges since security compromise happens at any individual system component may spread over a large part of the system quickly through networks. Examples for such challenges are software virus spread over the Internet that can infect a huge number of hosts in a short time periods and distributed

deny of service attacks that may generate overwhelming traffic from various locations in the Internet to block a web server. What makes the situation even worse is that improvement in the software and networking systems, including faster CPU, larger memory, and high throughput for data transmission, also strengthens the impact that security compromises occur at individual software can make to the entire ecosystem. Also the emerging Cloud computing paradigm and network virtualization technologies enable a converged infrastructure for data processing and communications, which may significantly strengthen the influence among software systems interconnected through networks [5]. In order to face these new security challenges, we need new methods to obtain insights about the security of a networked software ecosystem.

Similar situations exist in ecological systems as in software systems. It has been long appreciated in Biology that mono-cultures are extremely vulnerable to pests and diseases. Management practices such as fertilizing and thinning help maintaining a high plant quality may also facilitate the rapid development of pest infestations, just like faster networks help software virus spread more quickly. On the other hand, researchers have found that multiple culture ecological systems can effectively prevent pests and diseases outbreak. Diversity is an important Source of robustness in biological systems. A stable ecological system contains many different species. If the diversity is lost, a few species become dominant, the ecological systems become susceptible to infestation, then pests and diseases outbreak.

Inspired by biology and ecological results, researchers in computer science recently started investigating the relationship between diversity of a software ecosystem and the security of the system. Geer pointed out in [6] that a monopoly environment is harmful for computer system security. Once a host in a monopoly computing environment is infected by worms and virus, the worms and virus can spread out rapidly. In [13], Geer et al explicitly studied the relationship of software monoculture and security threat and specifically presented the risks to cybersecurity post by dominance of Microsoft products. The authors used Window32/Blaster worm in 2003 as an example to show danger from monoculture and claimed that more diverse operating systems would be limited susceptible systems and thus reducing the worm infections. More works on enhancing information security by increasing software diversity have been