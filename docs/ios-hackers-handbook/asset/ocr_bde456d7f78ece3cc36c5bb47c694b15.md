their IOCTL handlers. The handlers found can then be evaluated manually or attacked with an IOCTL fuzzer.

A second spot to look for vulnerabilities in kernel extensions is in the handlers for the network protocols they add. Each network protocol includes a number of interesting handlers that should be checked for vulnerabilities. The most commonly vulnerable code is located in the handlers called by the setsockopt() system call or that parse incoming network packets. To find these vulnerabilities you must first find all places in the code that register network protocols. At the binary level this comes down to calls of the function net_add_proto(). The first parameter to this function is a pointer to a proto_wsw structure, which, among general information about the new network protocol, also contains function pointers to all the protocol-specific handlers. The proto_wsw structure is defined as follows:

```
struct proto_wsw {
    short pr_type;                /* socket type used for */
    struct domain *pr_domain;     /* domain protocol a member of */
    short pr_protocol;            /* protocol number */
    unsigned int pr_flags;        /* see below */
    /* protocol-protocol hooks */
    void    (*pr_input)(struct mbuf **, int len);
        /* input to protocol (from below) */
    int    (*pr_output)(struct mbuf *m, struct socket *so);
        /* output to protocol (from above) */
    void    (*pr_ctlinput)(int, struct sockaddr *, void *);
        /* control input (from below) */
    int    (*pr_ctloutput)(struct socket *, struct sockopt *);
        /* control output (from above) */
    /* user-protocol hook */
    void    *pr_usrreq;
    /* utility hooks */
    void    (*pr_init)(void);         /* initialization hook */
    void    (*pr_unused)(void);       /* placeholder - fasttimo is removed */
    void    (*pr_slowtimo)(void);     /* slow timeout (500ms) */
    void    (*pr_drain)(void);        /* flush any excess space possible */
    int    (*pr_sysctl)(int *, u_int, void *, size_t *, void *, size_t*);
        /* sysctl for protocol */
    struct pr_usrreqs *pr_usrreqs;   /* supersedes pr_usrreq() */
    int    (*pr_lock)(struct socket *, int locktype, void *debug);
        /* lock function for protocol */
    int    (*pr_unlock)(struct socket *so, int locktype, void *debug);
        /* unlock for protocol */
    void    (*pr_getlock)(struct socket *so, int locktype);
    ...
};
```

The pr_input handler defined in this structure is called whenever a packet of the specific protocol is received and requires parsing. A vulnerability in