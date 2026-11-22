wait forever, or for a system time-out, as neither can write before reading. Breaking the programmed symmetry breaks the deadlock.

It is the fundamental asynchrony, or global non-determinism, which makes programming in this model difficult. Consider that we have n instruction streams, and that it is possible to give a time reference for any instruction in the overall system. Consider what the next state of the system is after a given instruction has executed. In the absence of any synchronisation, there are n possible choices of the next state of the system, following that n^2, etc. It is this exponential growth of trace that makes debugging process-based languages so very difficult. A classical situation is the manner in which a bug will mysteriously vanish when code to trace the system's behaviour is added to a faulty program. This is, of course, because the timing of the system has been altered.

This is one small section in a book covering all aspects of parallelism, and we restrict ourselves here to a discussion of one process-based language, OCCAM The reason this language has been chosen is because it is a complementary language to the transputer. Indeed, the OCCAM language is very intimately related to the transputer hardware, and it is recommended that this section and §3.5.4, describing the transputer, should be read together.

For more details about other process-based languages and a more general discussion on the theory of this approach, the reader is referred to an excellent introduction to this topic (Ben-Ari 1982), and the book Communicating Sequential Processes by Hoare (1986).

# 4.4.2 OCCAM — a minimalist approach

One of the most elegant schemes that has been proposed for process synchronisation is that implemented in communicating sequential processes (csp) (Hoare 1978, 1986), by unbuffered point-to-point communication. csp has been chosen by INMOS as the basis for a language for the transputer. That language is called OCCAM (May and Taylor 1984, INMOS 1984, Jones 1985, INMOS 1986, Pountain 1986a) and it is designed to support explicit hardware concurrency. It therefore reflects the concurrency found in the transputer, or to put it another way, transputers are designed to implement the programming language OCCAM very efficiently. Although transputers will also provide efficient implementation of most modern languages, concurrency in transputer systems is only available through OCCAM.

# (i) Processes and process construction

OCCAM programs can be described as processes which perform actions and terminate. This concept of the process can be viewed at many levels within the program. Indeed, the entire program can be considered as a process which