# Efficient public key encryption with user-friendly keywords search for searchable cloud storage

Kuo-Chang Chen$^1$, Yu-Chi Chen$^2$, Gwoboa Horng$^3$, and Raylin Tso$^4$

$^1$Department of Computer Science and Engineering, National Chung Hsing University, Taichung, Taiwan
$^1$s9756013@csmail.nchu.edu.tw
$^3$ghorng@cs.nchu.edu.tw
$^2$Institute of Information Science, Academia Sinica, Taipei, Taiwan
$^2$wychen@ieee.org
$^4$Department of Computer Science, National Chengchi University, Taipei, Taiwan
$^4$raylin@cs.nccu.edu.tw

**Abstract.** Protecting private data becomes very important in communication with the widespread adoption of the cloud storage system; for example, Dropbox, SkyDrive and iCloud. A user should be able to access his private data from cloud, and efficiently retrieves data which he wants. In fact, a straightforward solution to protecting user's private data is encryption. Relying on keyword search over the encrypted data is very useful and efficient to retrieve from the untrusted cloud storage. In this scenario, a sender can send encrypted data, and the receiver can generate trapdoors from keywords to retrieve those data which include the keywords. Recently, Zhang and Zhang proposed a field-free public key encryption with user-friendly keywords search. In this paper, we present a searchable public key encryption with user-friendly keywords search. The proposed scheme is secure based on secret sharing and the hardness of discrete logarithm problem. It is more efficient than Zhang and Zhang's scheme on computation. Moreover, we also analyze that this scheme satisfies some properties, which is suitable to data delivery/retrieval in cloud storage.

**Keywords.** Searchable encryption, keyword search, trapdoor, cloud storage, security.

# 1 Introduction

Cloud computing is significant for real-life applications for the last decade. Particularly, a user no longer carries a powerful device, since all the services are provided by cloud servers. With the widespread adoption of cloud computing, the user only holds a resource-constrained device, which may be like a smart phone. Therefore, cloud storages provide space in which a user can store his data. The user only asks for cloud