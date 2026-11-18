# A Fast Handover Control Scheme Using the Optimistic Ready-Tunneling (ORT) Approach

Meng-Shu Chiang<sup>1</sup> and Chung-Ming Huang<sup>2+</sup>

<sup>1</sup>Department of Computer Science and Information Engineering
Far East University, Tainan, Taiwan, R.O.C.
<sup>2</sup>Laboratory of Multimedia Mobile Networking
Department of Computer Science and Information Engineering
National Cheng Kung University, Tainan, R.O.C.
Correspondence: huangcm@locust.csie.ncku.edu.tw

**Abstract.** With the functionalities of obtaining new care-of-address (CoA) ahead
and building tunnels for packet forwarding during handover, the fast handover
scheme has better performance than Mobile IPv6. However, the handover per-
formance is downgraded if mobile node (MN) cannot finish the handover prepara-
tion before the associated link is broken. In this paper, we propose an optimistic
ready-tunneling (ORT) control scheme to resolve the aforesaid problems.
In the proposed ORT scheme, new access router (NAR) can prepare for a new
CoA and builds a tunnel for MN ahead when MN enters the domain of NAR. As a
result, MN can switch to the new network domain smoothly because of early
CoA acquisition and tunnel establishment during handover.

**Keywords:** mobile IPv6, fast handover, care-of-address, handover latency

# 1 Introduction

Mobile IPv6 [9], which was developed by the Internet Engineering Task Force (IETF),
is proposed to manage the mobility of mobile node (MN) over wireless networks. To re-
solve the problem of continuously data accessing. Mobile IPv6 designs the mechanism
of message exchange when the MN’s location is changing. Through the binding of home
network address and care-of-address (CoA), packets destined to MN will be redirected
by home agent (HA) to the MN’s new location. As a result, when MN changes its at-
tached point from one network to another, MN still receives data without disconnecting.
Although Mobile IPv6 solves the mobility issue, users still suffer from long handover
latency and packet loss[8].

The delay time caused by handover is called handover latency. The handover latency
consists of the time intervals of a layer 2 (L2) and a layer 3 (L3). The L3 handover is
complete after MN receives the first packet from NAR. Since Mobile IPv6 performs the
above procedures step by step during handover, the handover latency gap is significant
and it is not suitable for time-sensitive network applications.

* This research is supported by the National Science Council of the Republic of China, Taiwan
under the contract number NSC 102-2221-E-006 -114 -MY3.