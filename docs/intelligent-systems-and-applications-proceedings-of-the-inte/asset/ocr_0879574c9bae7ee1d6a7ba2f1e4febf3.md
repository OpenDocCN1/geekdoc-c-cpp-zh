# An Efficient Authentication and Service Key Agreement Scheme in IOT Environments

Jheng-Jia Huang$^1$, Wen-Sheng Juang$^{2*}$, and Chun-I Fan$^1$

$^1$Department of Computer Science and Engineering, National Sun Yat-sen University, Kaohsiung
$^2$Department of Information Management, National Kaohsiung First University of Science and Technology, Kaohsiung
$^*$wsjuang@nkfust.edu.tw

**Abstract.** In IOT environments, the device joining of a service group is flexible and quick and a device usually does not has a powerful computation and storage capacity. In this paper, in order to provide a secure service framework in the IOT environments, we proposed an efficient authentication and service key agreement scheme. Our proposed scheme can satisfy the nice properties including (1) flexible shared group service keys agreement, (2) low communication and computation cost, (3) mutual authentication, (4) session key agreement, (5) dynamic participation, and (6) no time synchronization problem. Also our scheme can achieve the security requirements including mutual authentication and preventing all various well-known attacks.

**Keywords:** authentication, service key agreement, IOT, network security

# 1 Introduction

In internet of things (IOT) [1-3], it may consist of a machine to machine network, a device to device network and a sensor network. In these environments, there are many devices connected to each other. Any node of IOT can use services or provide information to the other node. Therefore, any node of IOT can create a service group to provide a service to the other node.

In IOT environments, the computation and storage capacity of a node may not be powerful. Since this reason, the authentication and key agreement must be efficient in these environments. On the other hand, creating the service group and member joining in a group usually is quick and flexible. The traditional group authentication and member joining method usually is not suitable for these environments.

In order to provide the quick and flexible service group authentication and member joining for the IOT environments, there are some basic needed efficient and security requirements [4]. We describe these requirements in the following.

+   - Flexible shared group keys generation: The shared group keys generation and management between members of the service group is flexible and simple since the size of service group usually is very large.