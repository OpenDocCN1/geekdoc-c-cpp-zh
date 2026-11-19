# 9.5.1 Command-Line Arguments

The approach that we are going to take is to write scripts that allow us to specify all the information needed, including the names of the input and output files, on the command-line. In order to do this we need to discuss how we can get the command-line arguments into our programs in Scala.

When you run a program as a script in Scala, anything that appears on the command-line after the name of the script file is available in the program as an element of the Array args, which has the type Array[String]. We can get the values out of this Array the same way we would any other Array. You can refer to args(0) to get the first argument after the file name, args(1) to get the second, and so on. A simple example to illustrate the use of arguments would be a script that converts two arguments to Doubles and adds them.

```
println(args(0).toDouble+args(1).toDouble)
```

If we put this into a file called add.scala we could call it with the following command on the command-line.

```
scala add.scala 88 12
```

This would print 100.0 as the sum. The decimal point appears because the Strings were converted to a Double and so the sum is a Double and prints as a Double.

# 9.5.2 Mapping a File

To start off with, we will write a script that uses two command-line arguments for the input file name and the output file name. The heart of the script is a function that will read a file and write a modified file using a function that is passed in as a parameter to map from the character read to the one printed.

To make it so that the formatting is reasonable, the transform function will only be called for characters that are in the alphabet, whether they are uppercase or lowercase. This will leave white space and punctuation intact. Such a function could be written in the following way.

```
def mapFile(inFile:String,outFile:String,trans:Char=>Char) {
  val pw=new PrintWriter(outFile)
  val inSource=fromFile(inFile)
  for(c <- in) {
    pw.print(if(c>='a' && c<='z' || c>='A' && c<='Z') trans(c) else c)
  }
  in.close
  pw.close
}
```

Make sure you do the two calls to close at the end to clean up things before the function exits. Both pw and in are local variables so if you get out of this function you will not have any way to manually close them.

This function could be invoked with a simple identity function to make a copy of a file.

```
mapFile(args(0),args(1),c=>c)
```

The function c=>c simply returns whatever is passed into it. If you put this in a file that has imports for Source and PrintWriter, you can call it from the command-line specifying