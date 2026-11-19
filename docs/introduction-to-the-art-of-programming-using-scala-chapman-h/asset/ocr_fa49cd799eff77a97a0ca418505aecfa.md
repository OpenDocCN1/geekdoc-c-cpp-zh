ets yourself. For this reason, we will not be making much use of UDP in this book. The following example is as far as we will go.

```
import java.net._
import scala.collection.mutable

object DatagramDoubles {
  def packDouble(d:Double,v:mutable.IndexedSeq[Byte]) {
    var dlong = java.lang.Double.doubleToLongBits(d)
    for(i <- v.indices) {
      v(i) = dlong.toByte
      dlong >>= 8
    }
  }

  def unpackDouble(v:mutable.IndexedSeq[Byte]):Double = {
    val dlong = v.foldRight(0L)((b,dl) => (dl << 8) | (b & 0xff))
    java.lang.Double.longBitsToDouble(dlong)
  }

  def packArray(ds:Array[Double]):Array[Byte] = {
    val ret = new Array[Byte](8*ds.length)
    for(i <- ds.indices) packDouble(ds(i),ret.view(8*i,8*(i+1)))
    ret
  }

  def main(args:Array[String]) {
    if(args.length>1) {
      val socket = new DatagramSocket()
      val data = packArray(args.map(_.toDouble))
      val packet = new DatagramPacket(data,data.length,InetAddress.getByName("localhost"),8000)
      socket.send(packet)
    } else if(args.length==1) {
      val socket = new DatagramSocket(8000)
      val num = args(0).toInt
      val data = new Array[Byte](8*num)
      val packet = new DatagramPacket(data,data.length)
      socket.receive(packet)
      for(i <- 0 until num by 8) println(unpackDouble(data.view(i,i+8)))
    } else println("Specify one int for number to read or multiple doubles to send.\n")
  }
}
```

This code has the ability to send an Array of Doubles using UDP. Note that in order to pack the Doubles into an Array of bytes we use some calls in the Java library such as doubleToLongBits as well as bitwise operations like >>, <<, |, and &.

To run this code you first start the receiving end, as the receive method will block. If we want to send three numbers you could do that with scala DatagramPoint 3. This will just sit there until we run the sender with a call like this, scala DatagramPoint 2.3 7.8 1.8775. After this call the other instance will print out the three values on different lines.

Clearly this is code that you would only go through the effort to write if you really need the speed of UDP. Instead of hand packing the data you can also use the java.io.ByteArrayInputStream wrapped in either a java.io.DataInputStream or a