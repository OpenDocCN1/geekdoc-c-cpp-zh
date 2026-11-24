# 4 Actors

Open systems must support the addition of new components, the replacement of existing components, and dynamic changes in component interconnections. The actor model formalizes concurrent computation in open distributed systems (Hewitt, 1977; Agha, 1986).

The actor model assumes asynchronous communication to be the most primitive interaction mechanism. In the model, the communication medium is not explicit. Actors are first-class history-sensitive entities with an explicit identity used for communication. In response to an asynchronous message, an actor a may perform one or more of the following actions:

+   1. send a message to an acquaintance, an actor whose identity is known to the actor a,
+   2. create a new actor a\', with a given behavior b, or
+   3. become ready to receive a new message with new behavior b.

Openness in the actor model is thus supported as follows: new components can be added by creating new actors dynamically, replacement of existing components is modeled by modifying an actor's behavior, and dynamic changes in component interconnections are modeled by passing actor identities in messages and subsequently modifying actor behaviors, thereby altering the actor reference graph and potential future communications.

The actor model theory assumes fair communication and computation:

+   - message delivery is guaranteed, and
+   - an actor infinitely often ready to process a message eventually processes the message.

Fairness is very useful for reasoning about equivalences of actor programs but can be hard and expensive to guarantee in practical systems when distribution, failures, and potentially complex scheduling policies must be considered.