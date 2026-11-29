![](bbox=[0.31, 0.08, 0.69, 0.37])

Figure 1.7 Joseph Goguen

show that the structural operational semantics and the denotational semantics of the Bims language are equivalent in a very precise sense.

# 1.4 Applications of program semantics

The area of program semantics has turned out to be extremely useful in situations where it is important to give a precise description of the behaviour of a program. Here are some prominent examples.

# 1.4.1 Standards for implementation

The formal semantics of a programming language is not meant as an alternative to the informal descriptions of programming constructs found in introductory programming textbooks. A formal semantics serves a very different purpose, namely to act as a yardstick that any implementation must conform to.

The examples mentioned in Section 1.2 all helped make computer scientists aware of the fact that only a precise semantic definition can provide an exhaustive and implementation-independent account of all aspects of a programming language. Such an account is particularly necessary if one is a ‘superuser’ of the language whose task is to implement an interpreter or a compiler or, in general, to create a language-dependent programming