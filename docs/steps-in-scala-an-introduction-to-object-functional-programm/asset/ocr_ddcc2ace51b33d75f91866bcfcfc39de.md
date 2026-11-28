```
class NumD[V <: BaseOp](val value: Int) extends BaseD[V] {
  def perform(op: V) {
    op.computeNumD(this)
  }
}
```

```
class EvalOp extends BaseOp {
  var result: Option[Int] = None

  def apply[V <: BaseOp](data: BaseD[V]) = {
    data.perform(this) // this is problematic!
    result.get
  }

  def computeNumD[V <: BaseOp](data: NumD[V]) {
    this.result = Some(data.value)
  }
}
```

immediately yields a compiler error:

```
error: type mismatch;
  found   : EvalOp
  required: V
    data.perform(this)
          ^
one error found
```

The problem is that the perform method expects an operation of the generic type V, as can be seen from the definition of the BaseD[V] trait, but at the offending use site, this is of type EvalOp. Clearly, this is unrelated to V, at least as far as the compiler is concerned: there is no declaration anywhere that fixes V to EvalOp.

The solution, due to Madst Torgersen [73], is to use a trick. Since this does not have the correct type, we can provide it using an extra parameter self of type V. The changes affect our NumD data and the operation definitions, as seen in Figure 12.4.

After this change, it is straightforward to add the new data PlusD in a statically type-safe manner

```
trait PlusOp extends BaseOp {
  def computePlusD[V <: PlusOp](data: PlusD[V], self: V)
}
```