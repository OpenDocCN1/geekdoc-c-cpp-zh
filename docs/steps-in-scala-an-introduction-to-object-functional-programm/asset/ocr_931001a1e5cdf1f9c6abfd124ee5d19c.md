```
```scala
class Complex(val re: Double, val im: Double) {
  def + (x: Complex) =
    new Complex(re + x.re, im + x.im)
  // def + (x: Double) =
  // new Complex(re + x, im)

  def new Complex(re: Double, val im: Double) {
    def + (x: Complex) =
      new Complex(re + x.re, im + x.im)
    def unary_- = new Complex(-Re, -Im)
    def * (x: Complex) =
      new Complex(re * x.re - im * x.im,
                  re * x.im + im * x.re)
    def / (y: Complex) = {
      val denom = y.re * y.re + y.im * y.im
      new Complex((y.re * re + y.im * y.im) / denom,
                  (im * y.re - re * y.im) / denom)
    }
  }

  def ~ (exponent: Int): Complex =
    if(exponent == 0) Complex(1)(0)
    else if(exponent == 1) this
    else this * (this^(exponent-1))

  def toPolar = (radius, theta)
  private def radius = scala.math.sqrt(Re*Re + Im*Im)
  private def theta = scala.Math.atan2(Re, Im)
  override def toString =
    if (re == 0 && im == 0) "0"
    else if (im == 0) re.toString
    else if (re == 0) im + "i"
    else re + (if (im < 0) "" else "+") + im + "i"
}

object Complex{
  def apply(re: Double) (im: Double) = new Complex(re, im)
}

def zeroReal = Complex(0.0) _
object i extends Complex(0.0, 1.0)
implicit def DoubleToComplex(d: Double) = Complex(d)(0.0)
```
```

Figure 1.1 A Scala light weight user-defined type implementing complex numbers.

In a nutshell, operator overloading is a facility that allows users to provide additional functionality for any existing operator. Going one step further, it is possible to define new literals as operators.

In Scala the symbols / / start a comment that extends to the end of the current source line. Thus, the second definition of +, that is, the one that is commented out, should be useful when adding a variable that holds a complex number with a number literal (e.g., a+3). However, this approach cannot be used to handle the opposite case, that is, it cannot perform additions like 3+a. Fortunately, there are other better ways to handle problems like this. For example, it is possible to convert number literals implicitly to objects of the proper type by defining functions that