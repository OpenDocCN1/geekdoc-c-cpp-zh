Step 3 of file generation is executed. The DataNormalization object that was used by step three is obtained.

```
DataNormalization norm = generate.Step3(useOneOf);
```

The normalization object is then saved to an Encog persistence file. Encog persistence will be covered in greater detail in Chapter 7.

```
EncogPersistedCollection encog =
new EncogPersistedCollection(
Constant.TRAINED_NETWORK_FILE, FileMode.CreateNew);
encog.Add(Constant.NORMALIZATION_NAME, norm);
```

The Generate method makes use of methods from the GenerateData class. The GenerateData class is shown in Listing 6.2.

# Listing 6.2: The Forest Cover Data File Generation

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Normalize.Input;
using Encog.Normalize;
using Encog.Normalize.Output.Nominal;
using Encog.Normalize.Target;
using Encog.Normalize.Output;
using Encog.Normalize.Segregate.Index;
using Encog.Normalize.Segregate;

namespace Encog.Examples.Forest
{
    public class GenerateData : IStatusReportable
    {
        private IExampleInterface app;

        public GenerateData(IExampleInterface app)
        {
            this.app = app;
        }

        public void BuildOutputOneOf(DataNormalization norm,
            IInputField coverType)
        {
            OutputOneOf outType = new OutputOneOf(0.9, 0.1);
            outType.AddItem(coverType, 1);
```