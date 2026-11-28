![](bbox=[0.15, 0.09, 0.85, 0.26])

# FIGURE 7.6 Onion routing architecture.

a repressive regime, another may desire it to avoid being targeted by attempts to cross-sell unnecessary items by sites being accessed, while a third one may desire privacy because of unwarranted paranoia. Regardless of the validity or rationale for desiring privacy, it can be safely asserted that there would be a segment of people who would desire anonymity and privacy.

The current state-of-the-art technology for achieving privacy over the Internet is using the technology of onion routing [39]. The basic concept is shown in Figure 7.6.

Instead of connecting directly to the site on the Internet, the user interested in preserving its anonymity would connect to it via a set of intermediaries. The request will be passed randomly among the intermediaries, and finally one of the intermediaries will connect to the desired site. The site only knows the identity of the intermediary that it directly connects to and does not know the identity of the original client. Thus, the identity of the original client is preserved.

Furthermore, in order to not rely on the security characteristics of any of the intermediaries, the client would use a series of encryption schemes to route the packets among the set of intermediaries. It would randomly select a route among the different intermediaries. It would then perform a number of encryptions on the content that is to be forwarded, with each level of encryption containing a set of instructions to forward the packet to the last message. The final level of the encryption would indicate the site to which the message needs to be forwarded.

Let us consider the situation where the client C has decided to access a site S on the Internet using the path among intermediaries 1 through 4 as shown in Figure 7.7. The client C wants to send the information shown as Data in the figure to site S, but wants to hide its identity from S. The client C creates a packet that will encrypt the data such that only intermediary 4 can decrypt and extract the data sent to it. One way to do it will be via public key cryptography, for example, by encrypting the data contents with the public key of