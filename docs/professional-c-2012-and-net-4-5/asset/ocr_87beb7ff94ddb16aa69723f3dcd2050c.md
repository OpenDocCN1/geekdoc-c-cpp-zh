```
{
    string Name { get; }
    int NumberOperands { get; }
}
```

The CalculatorContract assembly doesn't require any reference to MEF assemblies. Only simple .NET interfaces are contained within it.

The add-in assembly SimpleCalculator contains classes that implement the interfaces defined by the contracts. The class operation implements the interface IOperation. This class contains just two properties as defined by the interface. The interface defines get accessors of the properties; internal set accessories are used to set the properties from within the assembly (code file AttributeBasedSample/SimpleCalculator/Operation.cs):

```
namespace Wrox.ProCSharp.MEF
{
    public class Operation : IOperation
    {
        public string Name { get; internal set; }
        public int NumberOperands { get; internal set; }
    }
}
```

The Calculator class provides the functionality of this add-in by implementing the ICalculator interface. The calculator class is exported as a part defined by the Export attribute. This attribute is defined in the System.ComponentModel.Composition namespace in the System.ComponentModel.Composition assembly (code file AttributeBasedSample/SimpleCalculator/Calculator.cs):

```
using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;
namespace Wrox.ProCSharp.MEF
{
    [Export(typeof(ICalculator))]
    public class Calculator : ICalculator
    {
        public IList<IOperation> GetOperations()
        {
            return new List<IOperation>()
            {
                new Operation { Name = "+", NumberOperands = 2 },
                new Operation { Name = "-", NumberOperands = 2 },
                new Operation { Name = "*", NumberOperands = 2 },
                new Operation { Name = "/", NumberOperands = 2 },
            };
        }

        public double Operate(IOperation operation, double[] operands)
        {
            double result = 0;
            switch (operation.Name)
            {
                case "+":
                    result = operands[0] + operands[1];
                    break;
                case "-":
                    result = operands[0] - operands[1];
                    break;
                case "*":
                    result = operands[0] * operands[1];
                    break;
                case "/":
                    result = operands[0] / operands[1];
            }
        }
    }
}
```