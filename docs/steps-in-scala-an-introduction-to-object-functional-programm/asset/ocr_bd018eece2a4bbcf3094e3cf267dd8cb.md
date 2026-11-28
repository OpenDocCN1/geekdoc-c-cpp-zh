# Exercise 2.13 Modify the definition of class cell so it can be extended.

Method set is overridden. Note that field backup is assigned the value of field contents, while this field gets its new value by invoking the method of the superclass – the keyword super refers to the superclass of the presently defined class.

Suppose we have opted to define class cell as follows

```
class newcell (protected var contents : Int){
  def this () = this(0)
  def get() = contents
  def set(n: Int) = {
    contents = n
  }
}
```

Unfortunately, it is not that obvious how one can define a subclass of this class. Instead of explaining how one can specify a subclass of this class, let us give a simple example that will make all the relevant details clear:

```
class renewCell (x : Int) extends newcell(x) {
  private var backup : Int = x
  override def set(n: Int) = {
    backup = this.contents
    super.set(n)
  }
  def restore() = contents = backup
}
```

Here x is a dummy variable that refers implicitly to field contents.

# Exercise 2.14 What will be the output of the following commands:

```
var C = new reCell(5)
println(C.get())
C.set(9)
println(C.get())
C.restore()
println(C.get())
```

We have seen what to do when declaring a subclass that has the same number of members initialized when constructing an object of this subclass. The question is: How can we declare a subclass with a different number of members which are