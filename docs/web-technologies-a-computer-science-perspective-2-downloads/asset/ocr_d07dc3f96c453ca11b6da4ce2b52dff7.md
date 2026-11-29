application that contains the following markup within its html element will cause a heading containing Hello World! to be displayed:

```
```html
<jsp:useBean id="testBean" class="my.TestBean" />
<head>
<title>
BeanTester.jspx
</title>
</head>
<body>
<h1>
<c:out value="${testBean.welcome}" />
</h1>
</body>
</html>
```
```

A Java class conforms with the JavaBeans specification for JSP purposes if it:

+   - Is public and not abstract.
+   - Has one or more public methods that follow one of the simple property design patterns of the JavaBeans specification (to be described).

Furthermore, if the class is going to be instantiated via the useBean standard action, as shown in this example, then the class must have a public no-argument constructor (which may be the constructor that is supplied automatically by Java when no constructor is explicitly declared). The class should also be contained in a named package, such as my, rather than in the default package (you'll need to import the class if it is not in a named package).

The class TestBean just defined conforms with these requirements. In particular, the getWelcome() method follows one of the two JavaBeans simple property design patterns, as explained in the next paragraph, and the class has a no-argument constructor (supplied automatically by Java, since no constructor is declared explicitly). Therefore, the useBean standard action shown successfully instantiates an object belonging to the TestBean class and associates the object with an EL variable name (testBean in this example). We'll refer to an object that is an instance of a class conforming with the JavaBeans specification requirements stated above as a bean. We'll cover useBean in detail in the next subsection.

If a method of a JavaBeans class is written in a way that conforms with one of the two JavaBeans simple property design patterns, then the method can be accessed by EL expressions as if it were a property of an object rather than a method. In the example, the getWelcome() method conforms with the getter simple property design pattern, which requires that the method be public, return a value (that is, it can not be void), take no arguments, and have a name starting with get followed by an uppercase letter. Because getWelcome() conforms with the getter design pattern, it has the effect of associating a bean property named welcome with each instance of testBean (the rules for obtaining the property name from the method name are described in the next paragraph). In our example, the getWelcome() method will be called automatically when a JSP document attempts