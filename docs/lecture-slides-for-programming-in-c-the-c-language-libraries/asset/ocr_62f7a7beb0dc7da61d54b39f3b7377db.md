+   - Use sequentially-consistent order unless there is a compelling case to do otherwise.

+   - In situations where semantics dictate a clear pairwise synchronization between threads, consider the use of acquire-release order if it can be easily seen to yield correct code.

+   - Only consider relaxed order in situations where the performance penalty of using a stronger order would be unacceptable.

+   - Be very wary of using relaxed order. Even world experts on the C++ memory model acknowledge that this can be tricky.

+   - Always have any code using relaxed order thoroughly reviewed by people who are extremely knowledgeable about memory models.