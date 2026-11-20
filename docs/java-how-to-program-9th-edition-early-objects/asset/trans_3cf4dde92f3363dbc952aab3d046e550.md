
25 <h:commandButton value="Reserve"
26 action="#{reservationBean.reserveSeat}"/>
27 </h:form>
28 <h3>#{reservationBean.result}</h3>
29 </h:body>
30 </html>

![](img/7bdfb16b216e105fe58410de9f72b932_1381_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1381_1.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1381_2.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1381_3.png)

Fig. 31.21 允许用户选择座位的 Facets 页面。（第 2 部分，共 2 部分）

ReservationBean.java 类 ReservationBean（图 31.22）定义了在 index.xhtml 页面中使用的 seatType、classType 和 result 属性以及 reserveSeat 方法。当用户在 index.xhtml 中单击“Reserve”按钮时，方法 reserveSeat 执行（第 57–74 行）。第 61–62 行使用服务端点接口对象（在第 22–23 行创建）来调用 Web 服务的 reserve 方法，将所选的座位类型和舱位类型作为参数传递。如果 reserve 返回 true，第 65 行将 result 设置为感谢用户预订的消息；否则，第 67–68 行将 result 设置为通知用户请求的座位类型不可用并指示用户重试的消息。

```
1 // Fig. 31.22: ReservationBean.java
2 // Bean for seat reservation client.
3
4 package reservationclient;
5
6 import com.deitel.reservation.Reservation;
7 import com.deitel.reservation.ReservationService;
8 import javax.faces.bean.ManagedBean;
9
10 @ManagedBean( name = "reservationBean" )
11 public class ReservationBean
12 {
13 // references the service endpoint interface object (i.e., the proxy)
14 private Reservation reservationServiceProxy; // reference to proxy
15 private String seatType; // type of seat to reserve
16 private String classType; // class of seat to reserve
17 private String result; // result of reservation attempt
18
19 // no-argument constructor
20 public ReservationBean()
21 {
22 // get service endpoint interface
23 ReservationService reservationService = new ReservationService();
24 reservationServiceProxy = reservationService.getReservationPort();
25 } // end constructor
26
27 // return classType
28 public String getClassType()
29 {
30 return classType;
31 } // end method getClassType
32
33 // set classType
34 public void setClassType( String classType )
35 {
36 this.classType = classType;
37 } // end method setClassType
38
39 // return seatType
40 public String getSeatType()
41 {
42 return seatType;
43 } // end method getSeatType
44
45 // set seatType
46 public void setSeatType( String seatType )
47 {
this.seatType = seatType;
} // end method setSeatType

// return result
public String getResult()
{
   return result;
} // end method getResult

// invoke the web service when the user clicks Reserve button
public void reserveSeat()
{
   try
   {
      boolean reserved = reservationServiceProxy.reserve(
         getSeatType(), getClassType() );

      if ( reserved )
         result = "Your reservation has been made. Thank you!";
      else
         result = "This type of seat is not available. " +
            "Please modify your request and try again.";
      } // end try
   catch ( Exception e )
   {
      e.printStackTrace();
   } // end catch
} // end method reserveSeat
} // end class ReservationBean
```

Fig. 31.22 | 座位预订客户端的页面 Bean。（第 2 部分，共 2 部分）

## 31.11 方程生成器：返回用户定义的类型

我们演示的大多数 Web 服务接收和返回原始类型实例。在 Web 服务中也可以处理类类型的实例。这些类型可以传递给 Web 服务方法或从中返回。

本节介绍了一个名为 EquationGenerator 的 RESTful Web 服务，用于生成 Equation 类型的随机算术方程。客户端是一个数学辅导应用程序，它接受用户希望尝试的数学问题的相关信息（加法、减法或乘法）以及用户的技能等级（1 指定使用 1 到 9 的数字的方程，2 指定涉及 10 到 99 的数字的方程，3 指定包含 100 到 999 的数字的方程）。然后，Web 服务生成由适当范围内的随机数字组成的方程。客户端应用程序接收 Equation 并向用户显示示例问题。

### 定义类 Equation

我们在图 31.23 中定义了类 Equation。本节中的所有程序在其对应的包中都包含此类的一个副本。除了包名称外，该类在每个项目中都是相同的，因此我们仅显示一次。与之前使用的 TextMessage 类一样，类 Equation 的服务器端和客户端副本彼此无关。为了使 JAXB 和 Gson 类能够正常进行序列化和反序列化，唯一的要求是类 Equation 在服务器和客户端上必须具有相同的公共属性。此类属性可以是公共实例变量，也可以是具有相应 set 和 get 方法的私有实例变量。

```
1 // Fig. 31.23: Equation.java
2 // Equation class that contains information about an equation.
3 
4 package com.deitel.equationgeneratorxml;
5 
6 public class Equation
7 {
8    private int leftOperand;
9    private int rightOperand;
10    private int result;
11    private String operationType;
12 
13    // required no-argument constructor
14    public Equation()
15    {
16       this( 0, 0, "add" );
17    } // end no-argument constructor
18 
19    // constructor that receives the operands and operation type
20    public Equation( int leftValue, int rightValue, String type )
21    {
22       leftOperand = leftValue;
23       rightOperand = rightValue;
24 
25       // determine result
26       if ( type.equals( "add" ) ) // addition
27       {
28          result = leftOperand + rightOperand;
29          operationType = "+";
30       } // end if
31       else if ( type.equals( "subtract" ) ) // subtraction
32       {
33          result = leftOperand - rightOperand;
34          operationType = "-";
35       } // end if
36       else // multiplication
37       {
38          result = leftOperand * rightOperand;
39          operationType = "*";
40       } // end else
41    } // end three-argument constructor
42 
43    // gets the leftOperand
44    public int getLeftOperand()
45    {
46       return leftOperand;
47    } // end method getLeftOperand
// required setter
public void setLeftOperand( int value )
{
   leftOperand = value;
} // end method setLeftOperand

// gets the rightOperand
public int getRightOperand()
{
   return rightOperand;
} // end method getRightOperand

// required setter
public void setRightOperand( int value )
{
   rightOperand = value;
} // end method setRightOperand

// gets the resultValue
public int getResult()
{
   return result;
} // end method getResult

// required setter
public void setResult( int value )
{
   result = value;
} // end method setResult

// gets the operationType
public String getOperationType()
{
   return operationType;
} // end method getOperationType

// required setter
public void setOperationType( String value )
{
   operationType = value;
} // end method setOperationType

// returns the left hand side of the equation as a String
public String getLeftHandSide()
{
   return leftOperand + " + " + operationType + " " + rightOperand;
} // end method getLeftHandSide

// returns the right hand side of the equation as a String
public String getRightHandSide()
{
return "" + result;
} // end method getRightHandSide

// returns a String representation of an Equation
public String toString()
{
   return getLeftHandSide() + " = " + getRightHandSide();
} // end method toString
} // end class Equation
```

Fig. 31.23 | 包含方程信息的 Equation 类。（第 1 部分，共 3 部分）

Fig. 31.23 | 包含方程信息的 Equation 类。（第 3 部分，共 3 部分）

第 19–40 行定义了一个构造函数，它接受两个表示左操作数和右操作数的 int 以及一个表示算术运算的 String。构造函数存储此信息，然后计算结果。无参构造函数（第 13–16 行）调用三参数构造函数（第 19–40 行）并传递默认值。

类 Equation 为实例变量 leftOperand（第 43–52 行）、rightOperand（第 55–64 行）、result（第 67–76 行）和 operationType（第 79–88 行）定义了 get 和 set 方法。它还为方程的左侧和右侧提供了 get 方法，并提供了一个 toString 方法，用于将整个方程作为 String 返回。只有同时具有 get 和 set 方法的实例变量才能被序列化。因为方程的不同侧以及 toString 的结果可以从其他实例变量生成，所以无需将它们通过网络发送。本案例中的客户端不使用 getRightHandSide 方法，但我们将其包含在内，以防将来的客户端选择使用它。

### 31.11.1 创建 EquationGeneratorXML Web 服务

图 31.24 介绍了 EquationGeneratorXML Web 服务的类，用于创建随机生成的 Equation。方法 getXml（第 19–38 行）接受两个参数：一个表示数学运算（"add"、"subtract" 或 "multiply"）的 String 和一个表示难度级别的 int。JAX-RS 会自动将参数转换为正确的类型，如果参数无法从 String 转换为目标类型，则会向客户端返回“未找到”错误。支持的转换类型包括整数类型、浮点类型、boolean 以及相应的类型包装类。

```
```
// Fig. 31.24: EquationGeneratorXMLResource.java
// RESTful equation generator that returns XML.
package com.deitel.equationgeneratorxml;

import java.io.StringWriter;
import javax.ws.rs.core.MediaType;
import javax.ws.rs.core.PathParam;
import javax.ws.rs.core.Path;
import javax.ws.rs.GET;
import javax.ws.rs.Produces;
import javax.ws.rs.core.Response; // utility class for common JAXB operations
import javax.xml.bind.JAXB;
```
```

Fig. 31.24 | 返回 XML 的 RESTful 方程生成器。（第 1 部分，共 2 部分）
