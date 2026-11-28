in order to add two list elements, is seen by scalac as if the programmer had typed

```
(x$1: Int, x$2: Int) => x$1.+(x$2)
```

The above is a function of two Int arguments, producing an Int result.

# Other advanced options

Plugin options We can extend scalac by writing plugins. These compiler plugins are software components that can be injected between the several compiler phases and whose role is to provide some new functionality. The plugins take advantage of internal scala API and so they must be compiled against the scala-compiler.jar that comes along with the Scala distribution. In contrast, normal, everyday applications mostly use the scala-library.jar. All these jars can be found under folder $SCALA_HOME/lib. From Table C.2, all the plugin-related options start with -Xplugin.

Disabling assertions Assertions, that is conditions that are checked and for which an exception is thrown if not found to hold, are enabled by default. If we use option -Xdisable-assertion, then we may get a slight performance gain, since a runtime check is omitted. The usual recipe is to enable assertions as long as an application or library is in development and testing phase and then disable them when going into “production” mode. Everyday practice, however, shows that people usually do not follow this advice and prefer to retain assertions all the time.

Compiling as a script Sometimes it is very convenient to write our little script in the most straightforward way and then use the -Xscript option to have the compiler wrap it as a normal Scala object. We have already used this technique in Appendix B, where the small findcmd script was simultaneously wrapped as an object and saved as jar file.

We must take special care to not include a package definition in the script, like in the following case:

```
// file: testscript-err.scala
package testopt
println(args.toList)
```

since, then, the compiler will complain

```
$ scalac -Xscript printargs testscript-err.scala
!!!
discarding <script preamble>
(fragment of testscript-err.scala):1: error: illegal start of
```