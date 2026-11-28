```
package testopt {
    final object testprintphase extends java.lang.Object
        with ScalaObject {
    def this(): object testopt.testprintphase = {
        testprintphase.super.this();
        ()
    };

    def factorial(x: Int): Int = if (x.<=(0))
        1
    else
        x.*(testprintphase.this.factorial(x.-(1)));

    private[this] val list: List[Int] =
        scala.List.apply[Int](0, 1, 2, 3);

    <stable> <accessor> def list: List[Int] =
        testprintphase.this.list;

    private[this] val map: List[Int] =
        testprintphase.this.list.map[Int]{
        ((eta$0$1: Int) =>
        testprintphase.this.factorial(eta$0$1))};

    <stable> <accessor> def map: List[Int] =
        testprintphase.this.map;

    private[this] val sum: Int =
        testprintphase.this.map.reduceLeft[Int](
        ((x$1: Int, x$2: Int) => x$1.+(x$2)));

    <stable> <accessor> def sum: Int =
        testprintphase.this.sum
    }
}
```

This output certainly looks more noisy than the previous one. The parts related to our discussion on types are clearly all the definitions (1st, map, sum) where explicit typing information has been added by the typer phase of scalac. For instance, the type of the anonymous function _+_, which we use as a parameter to reduceLeft