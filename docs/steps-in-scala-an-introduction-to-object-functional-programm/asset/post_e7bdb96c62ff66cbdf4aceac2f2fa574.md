
```scala
trait BaseD[T <: BaseD[T]] {
  def eval: Int
}

class NumD[T <: BaseD[T]](value: Int) extends BaseD[T] {
  def eval = value
}

class PlusD[T <: BaseD[T]](a: T, b: T) extends BaseD[T] {
  def eval = a.eval + b.eval
}
```

Figure 12.5 Generic, data-centric base definitions for the expression problem.

requirements of the F-bounds as introduced previously. The respective concrete implementations for NumD and PlusD are the fully type-safe extensions

```scala
class ReprNumD[T <: ReprD[T]](value: Int)
  extends NumD[T](value) with ReprD[T] {
  def repr = value.toString
}
```

```scala
class ReprPlusD[T <: ReprD[T]](a: T, b: T)
  extends PlusD[T](a, b) with ReprD[T] {
  def repr = a.repr + " + " + b.repr
}
```

## Fixing the bounds

One consideration with this approach is that the F-bounds requirement makes our classes unfinished in their implementation. In order to create instances for our data, we need to fix the bounds to something concrete. In a rather informal way, an F-bound of the form

```scala
type F[type T <: F[T]]
```

resembles a fixed-point equation

```scala
x = f(x).
```

Like in the case of the equation, we seek fixed types or, in other words, we seek to find the “fixed-point” of the type in the bound, so that we can use nongeneric versions of that data type. This is achieved by subclassing:

```scala
trait FRepD
  extends FRepD[FRepD]

class FRepNumD(value: Int)
  extends FRepNumD[FRepD](value)

class FRepPlusD(a: FRepD, b: FRepD)
  extends FRepPlusD[FRepD](a, b)
```

Notice how, once again, Scala's design decision to provide a primary constructor saves us from extra keystrokes and unnecessary verbosity. In Java, we would have to provide an implementation for the constructor and in there issue a super constructor call.

## 12.7 OO decomposition with abstract types

While most object-oriented languages allow the definition of abstract or “virtual” operations, Scala advances one step further and allows us to declare abstract types as well. These are types given in the body of a class or trait that are not precisely specified: their exact definition can either be left totally unspecified or be constrained. We can take advantage of this scheme in the context of the expression problem but we have to decide on what to abstract: the data type or the operation type? In the present section we will deal with an object-oriented decomposition that abstracts over data, first presented by Odersky and Matthias Zenger [60].

Now, abstract types need an enclosing type and since we are modeling a small expression language with operations, we start like this:

```scala
trait BaseLang {
  type Data <: BaseD

  trait BaseD {
    def eval: Int
  }

  class NumD(value: Int) extends BaseD {
    def eval = value
  }
}
```

In these base definitions, we can see that the data type Data is unspecified but yet constrained to always be a subtype of trait BaseD. Although Data is not used anywhere else here, we anticipate that it will be the key idea when it comes to extending our base language with new operations.

### Adding new data

Our approach, as can readily be seen, is not based on visitors. Thus, new data can be defined without difficulty. We could have included PlusD in BaseLang but it is easy to provide a new mini language with the extra data:

```scala
trait PlusLang extends BaseLang {
  class PlusD(a: Data, b: Data) extends BaseD {
    def eval = a.eval + b.eval
  }
}
```

The new language, PlusLang, enriches BaseLang with a representation of data addition. In the scope of PlusLang, the abstract type Data has no further refinement, so it retains the constraints of the base language. BaseLang, being a subtype of BaseD. By definition, PlusLang has all the data of BaseLang and, consequently, their operations.

One concern with the approach so far is that, since we base everything on top-level traits, we have nothing concrete to instantiate and use directly. Actually, the main issue is that the abstract type Data needs to be made equal to something known. For example, if we just try to make PlusLang concrete by defining an object

```scala
object PlusLang extends PlusLang {
  val n1: Data = new NumD(1)
}
```

the error is unavoidable

```
found   : NumD
required: Data
val n1: Data = new NumD(1)
              ^
one error found
```

To correct the situation, we make Data equal to BaseD

```scala
object PlusLang extends PlusLang {
  type Data = BaseD
  val n1: Data = new NumD(1)
}
```

and now we can use the newly created object without problem. What saved us previously was just the intentional type we gave to n1. In fact, if we try to compile without the n1 immutable value

```scala
object PlusLang extends PlusLang
```

the compiler gives no warnings or errors, but unfortunately we have rendered the object unusable for our purpose. The reason is exactly the fact that type Data has not been assigned a known value (BaseD in this case). A session with the interpreter sheds some more light:

```scala
scala> import PlusLang._
scala> val (n1, n2) = (new NumD(1), new NumD(2))
scala> val n3 = new PlusD(n1, n2)
<console>:8: error: type mismatch;
 found   : NumD
 required: Data
 val n3 = new PlusD(n1, n2)
         ^
<console>:8: error: type mismatch;
 found   : NumD
 required: Data
 val n3 = new PlusD(n1, n2)
         ^
```

So, the moral is we must not forget to fix the data type.

### Adding new operations

The next step is to introduce a new operation. Since operations are built into the data types, we will have to create a new language for which the base type incorporates the new operation. Also, we must “patch” the already defined types of the base language with the new operation:

```scala
trait ReprLang extends BaseLang {
  type Data <: BaseD
}

trait BaseD extends super.BaseD {
  def repr: String
}

class NumD(value: Int) extends super.NumD(value) with BaseD {
  def repr = value.toString
}
```

We have explicitly declared that BaseD extends super.BaseD. The reason is that in Scala the new definitions simply shadow the previous ones and overriding is not the default option. For this, the super qualifier is needed in ReprPlusLang to access the trait BaseD of the same name in BaseLang. Other than this technical detail, the enriched BaseD contains the new repr operation and the same is done with NumD.

Having defined the new operation, we can mix in the several languages to create variations of the desired functionality. For example, if we need a language that support both the repr operation and the PlusD data, we can mix in PlusLang and ReprLang:

```scala
trait ReprPlusLang extends PlusLang with ReprLang {
    class PlusD(a: Data, b: Data) extends super.PlusD(a, b)
        with BaseD {
        def repr = a.repr + " + " + b.repr
    }
}
```

and then use it right away

```scala
object FixedReprPlusLang extends ReprPlusLang {
    type Data = BaseD

    val n1: Data = new NumD(10)
    val n2: Data = new NumD(13)
    val n3: Data = new PlusD(n1, n2)
}
...
scala> println(FixedReprPlusLang.n3.repr)
res0: String = 10 + 13
```

Inside ReprPlusLang, the Data type refers to trait BaseD of ReprLang, so the parameters a and b already contain a repr method.

### Exercise 12.5

So far, our operations return primitive types, for example, Int and String. Design a nondestructive negate operation with the following signature

```scala
def negate: Data
```

where Data is the abstract type used as previously. Note that the requirement is that negate does not just return an Int but an expression of our mini language. For example, a NumD instance is expected to return another NumD instance with the underlying Int value negated.

## 12.8 Operation-centric decomposition with abstract types

We now turn to the dual approach, again leveraging abstract type members in the context of trait-based expression languages that are extended in order to provide the extra functionality. Our base language is defined in Figure 12.6. The extension

```scala
trait BaseLang {
  type Operation <: BaseOp
  trait BaseE {
    def perform(op: Operation)
  }
  trait BaseOp {
    def computeNum(data: NumB)
  }
  class NumB(val value: Int) extends BaseE {
    def perform(op: Operation) {
      op.computeNum(this)
    }
  }
  class EvalOp extends BaseOp {
    this: Operation =>
    var result: Option[Int] = None
    def apply(data: BaseE) = {
      data.perform(this) // this is Operation
      result.get
    }
    def computeNum(data: NumB) {
      this.result = Some(data.value)
    }
  }
  def newEvalOp(): EvalOp with Operation
  object eval {
    def apply(data: BaseE) = newEvalOp()(data)
  }
}
```

Figure 12.6 Base language for an operation-centric decomposition of the ExP with abstract type members.
