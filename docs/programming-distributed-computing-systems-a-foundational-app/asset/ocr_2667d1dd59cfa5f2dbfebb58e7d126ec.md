# # Preface

This book has two main goals: first, to teach the fundamental theories of concurrent computation, with a special focus on how they help design and reason about distributed and mobile computing systems, and second, to teach programming languages that help develop correct computing systems at a high level of abstraction.

In the theoretical part, we cover modern theories of concurrent computation, including the π calculus, the actor model, the join calculus, and mobile ambients. In the practical part, we present programming languages that follow the aforementioned theoretical models, in particular the Pict programming language, the SALSA programming language, and the JoCaml programming language. While the focus is on those concurrency models and languages, I will also refer to related theoretical models and related programming languages as appropriate to illustrate alternative concurrency models and programming language designs.

This book has been written mainly for researchers and graduate students working in the area of programming technology for distributed computing. The book can also be used as a textbook for advanced undergraduate students in computer science who want to learn to develop distributed computing systems following well-founded concurrent computing models and theories.

This book is unique in helping bridge the gap between the theory and the practice of programming distributed computing systems.

# ## On the Connection between Theory and Practice

The book structure has been designed to make the link between the theories of concurrency and the programming languages as clear as possible. In particular, there is a clear parallel between part I chapters and part II chapters, as outlined in table P.1.

I am not aware as of this writing, of a high-level programming language whose concurrency model follows the mobile ambients theory (chapter 6). However, if and