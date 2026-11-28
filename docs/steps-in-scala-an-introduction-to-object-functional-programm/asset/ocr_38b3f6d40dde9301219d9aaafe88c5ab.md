operations. It definitely seems like a huge success, but not quite so, as the following arguments reveal.

First of all, we have departed a little from the standard naming conventions of the Visitor design pattern, where the usual method names are accept when we are in the definition of data and visit when we are in the definition of the Visitor itself. The reason for this is to be semantically closer to our problem domain.

Then, taking into consideration our mappings accept -> perform and visit -> compute according to the Visitor design pattern the typical implementation of any accept/perform method delegates to the appropriate visit/compute method of the visitor; as seen in Figure 12.2. This means the visitor needs to know the exact type of the data it is visiting, as demonstrated by the use of the computeNumD method.

Note the functional appeal of Eval10p: since the visitor's role is to evaluate expressions, we introduce an apply method. Having this feature, it is easy to instantiate

```
trait BaseD {
  def perform(op: BaseOp)
}

class NumD(val value: Int) extends BaseD {
  def perform(op: BaseOp) {
    op.computeNumD(this)
  }
}

trait BaseOp {
  def computeNumD(data: NumD)
}

class EvalOp extends BaseOp {
  var result: Option[Int] = None

  def apply(data: BaseD) = {
    data.perform(this)
    result.get
  }

  def computeNumD(data: NumD) {
    this.result = Some(data.value)
  }
}
```

Figure 12.2 Operation-centric decomposition for the expression problem.