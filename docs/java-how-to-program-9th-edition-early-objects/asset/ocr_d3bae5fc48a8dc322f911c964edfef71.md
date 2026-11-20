```
```
return "" + result;
} // end method getRightHandSide

// returns a String representation of an Equation
public String toString()
{
   return getLeftHandSide() + " = " + getRightHandSide();
} // end method toString
} // end class Equation
```
```

Fig. 31.23 | Equation class that contains information about an equation. (Part 3 of 3)

Lines 19–40 define a constructor that takes two ints representing the left and right operands, and a String representing the arithmetic operation. The constructor stores this information, then calculates the result. The parameterless constructor (lines 13–16) calls the three-argument constructor (lines 19–40) and passes default values.

Class Equation defines get and set methods for instance variables leftOperand (lines 43–52), rightOperand (lines 55–64), result (line 67–76) and operationType (lines 79–88). It also provides get methods for the left-hand and right-hand sides of the equation and a toString method that returns the entire equation as a String. An instance variable can be serialized only if it has both a get and a set method. Because the different sides of the equation and the result of toString can be generated from the other instance variables, there's no need to send them across the wire. The client in this case study does not use the getRightHandSide method, but we included it in case future clients choose to use it.

# 31.11.1 Creating the EquationGeneratorXML Web Service

Figure 31.24 presents the EquationGeneratorXML web service's class for creating randomly generated Equations. Method getXml (lines 19–38) takes two parameters—a String representing the mathematical operation ("add", "subtract" or "multiply") and an int representing the difficulty level. JAX-RS automatically converts the arguments to the correct type and will return a "not found" error to the client if the argument cannot be converted from a String to the destination type. Supported types for conversion include integer types, floating-point types, boolean and the corresponding type-wrapper classes.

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

Fig. 31.24 | RESTful equation generator that returns XML. (Part 1 of 2).