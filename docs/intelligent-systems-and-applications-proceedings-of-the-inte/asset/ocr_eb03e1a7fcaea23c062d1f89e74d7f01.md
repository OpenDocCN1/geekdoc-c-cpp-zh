In what follows, we discuss the aspect on native or non-native of this situation. Obviously, a static variable is in as the same level as a method or a class, therefore, it is non-native. Note that this extension is different from “CC accesses a global variable of class SC”. This extension focuses on the coupling strength between target class and CC instead of the coupling strength between the static variable OC and CC in the target class. Without this extension, if target class only contains static variables or methods, there will be no relationships or coupling strength between target class and any other classes.

# 3.5 Extension 5: Constructor Invocation

In some cases, the client class only invokes the constructor of the server class but does not invoke any methods of the server class. Table 7 shows an example of these cases. Although an object of type SC is created, CC does not do any method invocations or attribute accesses to SC, and hence there is no coupling relationships between CC and SC according to the original metrics.

In considering whether the change in SC leads to potential change in CC, the result is obvious: when the arguments of the constructor in server class are changed, the code in client class need to be modified as well. According to this situation, we add an extension to the original metrics: once a constructor of a SC is called by CC, there will be a coupling relationship and coupling strength between CC and SC.

In the example, methodCC1 returns a SC object, and hence this object is not just the representation of the status of CC, and there is message passing between it and the classes other than CC. Therefore, this extension is non-native.

In the case 2 of Table 8, there are coupling relationships between CC and MyOuter as well as CC and SC because SC is an inner class of MyOuter and can only exist when MyOuter class exists.

# TABLE 6 STATIC MEMBERS

| | | SC is unstable | |
| | | Invoke/realize methods (Access to interface) | Access to attributes, getters (Access to implementation) |
| SC is non-native to CC | CC accesses static attributes or static methods in class SC | class CC /* the following expression appears in CC */ SC.methodSC1(); } | class CC /* the following expression appears in CC */ SC.attributesC1; } |