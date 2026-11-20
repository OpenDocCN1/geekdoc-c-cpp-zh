codes and transfers them to primary memory. It also loads any of the .class files provided by Java that your program uses. The .class files can be loaded from a disk on your system or over a network (e.g., your local college or company network, or the Internet).

![](bbox=[0.14, 0.18, 0.86, 0.34])

Fig. 1.8 | Typical Java development environment—loading phase.

# Phase 4: Bytecode Verification

In Phase 4, as the classes are loaded, the bytecode verifier examines their bytecodes to ensure that they’re valid and do not violate Java’s security restrictions (Fig. 1.9). Java enforces strong security to make sure that Java programs arriving over the network do not damage your files or your system (as computer viruses and worms might).

![](bbox=[0.14, 0.51, 0.86, 0.64])

Fig. 1.9 | Typical Java development environment—verification phase.

# Phase 5: Execution

In Phase 5, the JVM executes the bytecodes to perform the program’s specified actions (Fig. 1.10). In early Java versions, the JVM was simply a Java-bytecode interpreter. Most programs would execute slowly, because the JVM would interpret and execute one bytecode at a time. Some modern computer architectures can execute several instructions in parallel. To-day’s JVMs typically execute bytecodes using a combination of interpretation and just-in-time (JIT) compilation. In this process, the JVM analyzes the bytecodes as they’re interpreted, searching for hot spots—bytecodes that execute frequently. For these parts, a just-in-time (JIT) compiler, such as Oracle’s Java HotSpot™ compiler, translates the bytecodes into the computer’s machine language. When the JVM encounters these compiled parts again, the faster machine-language code executes. Thus programs actually go through two compilation phases—one in which Java code is translated into bytecodes (for portability across JVMs on different computer platforms) and a second in which, during execution, the bytecodes are translated into machine language for the computer on which the program executes.