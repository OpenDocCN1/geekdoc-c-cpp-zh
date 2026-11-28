```
import java.io.FileReader

if ( args.length != 1 )
println("Usage: ramint input-file")
else {
try {
val reader = new FileReader(args(0))
val result =
RAMparser.parseAll(RAMparser.commands, reader)
if ( result.successful ) {
val parseTree = result.get
eval(parseTree.cmds)
}
else
println(result)
} catch {
case e : Exception =>
println("File "
```

Figure 4.4 Putting together the RAM++ parser and the evaluator.

We defined the parser as well as the evaluator of RAM++. The next step is to put these things together in order to build a RAM++ interpreter. We will proceed by assuming that the name of the file that contains the RAM++ source code will be given as a command line argument (see Section 2.9). The “main” program of the RAM++ interpreter is shown in Figure 4.4.

The input file is opened using an instance of the standard Java FileReader class. This is a class that can be used to read files that contain only characters, that is, files that do not contain raw bytes. Since the name of the input file is supplied as a command line argument, we need to make sure that one and only one command argument is supplied. Otherwise, the interpreter must print some error message.

Of course, the fact that some user has supplied a command line argument does not mean that this argument is the name of an existing file. Thus, we need to make sure that Scala can open and read the contents of the file. This is exactly why the code that opens and reads the input file is inside a try-block. The command that follows

```
val result = RAMparser.parseAll(RAMparser.commands, reader)
```

creates an object either of type Success [8] or of type Failure. Both types are case classes in a class hierarchy in which the top class is trait ParseResult. The flag field successful is used to determine whether the parser has succeeded or