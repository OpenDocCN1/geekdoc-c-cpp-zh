that falls outside the scope of this book and so we stop here our presentation of tables and their capabilities.

# 6.11 Applets

An applet is a program written in any language that runs atop the JVM and which can be included in an HTML page, just like an image can be included in such a page. In order to view such a page, one needs to use a Java technology-enabled browser (by default most current browsers are Java technology-enabled). In order to include an applet in an HTML page, one needs to know the basics of the HTML <APPLET> tag. However, for our needs the following general form of the tag is enough:

```
<applet code="AppletSubclass.class"
archive="custom.jar,scala-swing.jar,scala-library.jar"
width="500" height="500">
</applet>
```

The attribute archive is used to specify the location of one or more Java archive files. In this particular example, we list the standard Scala library archives scala-library.jar and scala-swing.jar. Naturally, a better idea would be to bundle these libraries with the final archive (see appendix B for more details), but here we want to make things as simple as possible.

Building applets is similar to the construction of ordinary GUI applications. However, there are some differences. The skeleton code that follows shows the general structure of an applet:

```
class SkeletonApplet extends Applet {
object ui extends UI with Reactor {
override def init : Unit = { ... }
override def start : Unit = { ... }
override def stop : Unit = { ... }
}
}
```

Abstract class Applet.UI declares the three methods shown above and provides a redefinition of "field" contents. Trait Reactor defines the methods listenTo and deafTo whose effect is to remove events from the event listener. Method init is called by the browser to inform the applet that it has been loaded into the system, method start is called to inform the applet that it should start its execution, and method stop is called to inform the applet that it should stop its execution. Typically, one should use init to initialize some variables, nevertheless, this is not necessary in most cases. So one can have the whole code of an applet in