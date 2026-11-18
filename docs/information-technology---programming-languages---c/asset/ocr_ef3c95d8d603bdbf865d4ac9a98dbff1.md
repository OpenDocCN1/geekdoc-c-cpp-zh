potentially implemented as parallel operations on platforms that support such processing. The random number component provides facilities for generating pseudo-random numbers.

+   11 The input/output library (Clause 27) provides the iostream components that are the primary mechanism for C++ program input and output. They can be used with other elements of the library, particularly strings, locales, and iterators.

+   12 The regular expressions library (Clause 28) provides regular expression matching and searching.

+   13 The atomic operations library (Clause 29) allows more fine-grained concurrent access to shared data than is possible with locks.

+   14 The thread support library (Clause 30) provides components to create and manage threads, including mutual exclusion and interthread communication.

# 17.2 The C standard library [library.c]

1 The C++ standard library also makes available the facilities of the C standard library, suitably adjusted to ensure static type safety.

2 The descriptions of many library functions rely on the C standard library for the signatures and semantics of those functions. In all such cases, any use of the restrict qualifier shall be omitted.

# 17.3 Definitions [definitions]

# 17.3.1 arbitrary-positional stream [defns.arbitrary.stream]

a stream (described in Clause 27) that can seek to any integral position within the length of the stream [Note: Every arbitrary-positional stream is also a repositional stream. — end note]

# 17.3.2 block [defns.block]

place a thread in the blocked state

# 17.3.3 blocked thread [defns.blocked]

a thread that is waiting for some condition (other than the availability of a processor) to be satisfied before it can continue execution159)

# 17.3.4 character [defns.character]

<Clauses 21, 22, 27, and 28> any object which, when treated sequentially, can represent text [Note: The term does not mean only char, char16_t, char32_t, and wchar_t objects, but any value that can be represented by a type that provides the definitions specified in these Clauses. — end note]

# 17.3.5 character container type [defns.character.container]

a class or a type used to represent a character

159) This definition is taken from POSIX.

§ 17.3