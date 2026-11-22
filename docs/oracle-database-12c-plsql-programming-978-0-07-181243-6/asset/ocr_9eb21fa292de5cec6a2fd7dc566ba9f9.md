12. Which of the following clauses are supported in PL/SQL? (Multiple answers possible)
A. An INLINE clause
B. A PIPELINED clause
C. A DETERMINISTIC clause
D. A NONDETERMINISTIC clause
E. A RESULT_CACHE clause

**B, C, and E are correct.** PIPELINED, DETERMINISTIC, and RESULT_CACHE are valid function clauses.

13. Which call notations are supported by the Oracle Database 12c database? (Multiple answers possible)
A. Positional notation
B. Named notation
C. Mixed notation
D. Object notation
E. Exclusionary notation

**A, B, C, and E are correct.** Positional, named, mixed, and exclusionary notation are supported. There isn't any such thing as object notation.

14. Which of the following isn't possible with a result cache function in the Oracle Database 12c database? (Multiple answers possible)
A. A definer rights deterministic pass-by-value function
B. An invoker rights deterministic pass-by-value function
C. A definer rights nondeterministic pass-by-value function
D. An invoker rights nondeterministic pass-by-value function
E. A definer rights nondeterministic pass-by-reference function

**A, B, C, and D are correct.** You can create result cached functions for any pass-by-value functions, as of Oracle Database 12c. Prior to Oracle Database 12c, you could not implement options B and D because invoker rights programs weren't supported.

15. Which of the following are specifically backward-compatible Oracle 8i Database compiler directives?
A. RESTRICT_ACCESS
B. INLINE
C. AUTONOMOUS
D. DETERMINISTIC
E. EXCEPTION_INIT

**A is correct.** Oracle supports only the RESTRICT_ACCESS compiler directive for Oracle 8i Database backward compatibility. The AUTONOMOUS, EXCEPTION_INIT, and INLINE compiler directives were introduced in prior releases but are also part of this release.