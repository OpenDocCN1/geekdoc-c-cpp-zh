
## 14 Compositional Modeling

We have seen many different uses of composition in the previous chapters. In this chapter we are going to take a closer look at the use of composition as a general modeling technique to break down larger models into smaller models.

We are going to look at an example that illustrates how this technique can be applied to real-life complex application-level network protocols. Such protocols are abundant. Modern software architectures rely heavily on the fact that two parties that need to communicate, for example a client and a server, or two servers, do so by using a well-defined (application-level network) protocol.

We then discuss some of the main properties of model program composition and provide a summary of the various uses of model program composition.

### 14.1 Modeling protocol features

A real-life protocol can be intrinsically complex. There are several reasons for this. A protocol typically has multiple layers and depends on or uses other protocols. In a good protocol design, internal details of the underlying protocols should not leak out and the layering principle should be maintained. Another reason is that a protocol typically includes many different features within a single layer. Intuitively, a feature is a part or an aspect of the overall functionality of the protocol. Features interact and together define the protocol as a whole.

An important property of protocols is that enough information is present in messages, usually in message headers, so that it is possible to maintain a consistent view of the state of the protocol on both sides of the protocol users.

In the protocol model in this chapter, the actions of the model program represent the messages of the protocol. A run of the model program represents a session where client and server exchange messages, as shown in Figure 14.18. The steps we follow in the feature-oriented modeling of a protocol are the following:

- 1. First, the *action vocabulary* is identified. Typically the action vocabulary corresponds to the set of possible value combinations of particular fields in the message header. Consider for example two fields, one that identifies whether a message is a `Request` or a `Response`, and another field that identifies a particular operation that is being performed, say a `Read` or a `Write`. The actions symbols could then be `ReadRequest`, `ReadResponse`, `WriteRequest`, `WriteResponse`.

- 2. Second, a mapping is defined from concrete messages "on the wire" to abstract actions in the model program. This mapping may omit all fields of a message that are not used in any of the features. For example, fields that represent layout constraints on the message structure may be omitted.

- 3. Third, a separate model program is written for each feature. The state variables of the feature model programs should be disjoint, so that independent analysis of the feature model programs is possible.

- 4. Finally, some or all of the feature model programs, say $M_1, M_2, ..., M_k$, can be composed into a model program $M_1 \times M_2 \times ... \times M_k$ to validate feature interactions or to be used as the contract during conformance testing.

### 14.2 Motivating example: a client/server protocol

We are considering a sample client/server protocol that supports various operations on shared resources across different machines. Here we are considering a fixed client and a fixed server. The sample protocol model is called SP here. There are two kinds of messages, *requests* and *responses*. All requests are initiated by the client and all responses are sent by the server. The feature model programs shown here are realistic approximations of the corresponding features described in the document. We have omitted certain details that are not relevant for explaining the ideas. The full protocol contains over 300 pages of natural language specification, and the complete model program would allow all in all comprise between 20 and 30 feature model programs. The following features are considered here:

- Credits feature is a variation of the *sliding window* algorithm (Section 14.2.1, below) that enables the client and the server to maintain a consistent view of which message IDs are used.
- Cancellation feature enables prior requests from the client to be cancelled later by the client.
- Commands feature ensures that response messages from the server match with respect to the particular commands being requested by the client.
- Setup feature is a handshake between the client and the server that activates the protocol.

Only a subset of the information that is present in the concrete messages of the protocol is relevant for modeling these protocol features. Therefore, concrete messages of the protocol are mapped to the abstract actions of the model program as follows. Each message has a particular command field that indicates the operation requested by the client or responded by the server. For this protocol it is natural to map the kind of the message, that is, whether it is a request or a response message, together with the command field of the message to one action symbol. This is because there are only a couple of dozen commands in total and different features are very naturally related to different groups of commands. Without loss of generality, we suppose that the commands are Setup, Work, and Cancel. The corresponding action symbols are as follows:

- RegSetup and RegWork are action symbols that represent requests from the client to execute the commands Setup and Work, respectively. A setup (work) request is an action RegSetup(m, c) (RegWork(m, c)), where m is a message ID and c is a number of requested credits.
- ResSetup and ResWork are action symbols that represent responses from the server to commands Setup and Work, respectively. A setup (work) response is an action ResSetup(m, c, s) (ResWork(m, c, s)), where m is a message ID, c is a number of granted credits, and s is a status value.
- Cancel is used as an action symbol that represents a request from the client to cancel a previous operation; that is, the command is Cancel. A cancel request has the form Cancel(m), where m is a message ID. There is no response to a cancel request.

Each action symbol has a number of parameters that corresponds to the number of relevant fields in the messages. As said, not all of the fields of messages are relevant. If we were to consider more features of the protocol, the number of parameters of the action symbols would be bigger but the remaining arguments would be ignored in the model programs of the above features.

### 14.2.1 Credits feature

The protocol is designed to prevent the client from overwhelming the server with too many requests. The client can only use certain message identifiers to communicate with the server. Each identifier can only be used once. The identifiers that the client can use can be seen as a pool of numbers. The client can ask for additional credits in the requests that it sends to the server in order to expand the pool. The server may grant credits in its responses to the client. The number of credits granted by the server determines how the pool grows or shrinks as time progresses. There is quite a lot of implementation freedom in the way that the server can grant credits and in the way that the client can ask for new credits or use the available message IDs.

This is an example of a sliding window protocol. Here the pool of identifiers is the “window” whose contents change or “slide” as time progresses. However, the pool is not necessarily a consecutive interval of numbers because the client does not have to pick the numbers from the pool in any particular order.

This feature is defined uniformly for all of the commands that are communicated between the server and the client, except for Cancel.

#### State variables

The model program of the credits feature is shown in Figure 14.1. The model program has three state variables: window is the set of all message IDs that the client may use to send new requests to the server, requests is a map containing all the outstanding credit requests with message IDs as keys, and maxId is the largest ID that has been granted by the server. In the initial state of the model program the only possible message ID is 0, the maximum ID is also 0, and there are no pending requests.

#### Actions

The action vocabulary of the credits model program consists of the action symbols RegSetup, RegWork, ResSetup, and ResWork. The action symbol Cancel is not in the vocabulary.

In order to use features and composition most effectively, we treat the relation between actions and methods more freely here than in previous examples. The actions (ResSetup etc.) which were defined at the beginning of Section 14.2 are distinct from the methods (Res etc.) in the code in Figure 14.1; they have different names and different parameters. It is the actions that appear in the traces (Figure 14.18 etc.), not the methods.

Each action is associated with its method (ResSetup with Res etc.) by labeling the method with an Action attribute whose argument indicates the action names and parameters, following the rules given in Appendix A. Two or more actions may use the same update rule (that is why actions and methods have different names here). For example, the setup response and the work response actions ResSetup and ResWork both use the update rule Res. Furthermore, these actions have three parameters but the update rule only has two. An underscore _ in the attribute indicates that the action’s third parameter is not used by this update rule. These same two actions are associated with a different update rule (also named Res) in the cancellation model program (Figure 14.7). In that rule, it is the action’s second parameter which is not used.

In the product model program which is formed by composition, the actions of the separate model programs are combined. When a combined action executes, all of its update rules execute and all of its parameters are used. It is the actions (the
