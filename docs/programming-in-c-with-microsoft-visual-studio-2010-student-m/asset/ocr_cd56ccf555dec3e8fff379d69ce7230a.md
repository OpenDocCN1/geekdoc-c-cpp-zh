At the end of this task, your code should resemble the following code example.

```
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using DeviceControl;
namespace MeasuringDevice
{
    public class MeasureLengthDevice : IMeasuringDevice
    {
        public MeasureLengthDevice(Units deviceUnits)
        {
            unitsToUse = deviceUnits;
        }

        public decimal MetricValue()
        {
            decimal metricMostRecentMeasure;

            if (unitsToUse == Units.Metric)
            {
                metricMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            }
            else
            {
                // Imperial measurements are in inches.
                // Multiply imperial measurement by 25.4 to convert
                // from inches to millimeters.
                // Convert from an integer value to a decimal.
                decimal decimalImperialValue;
                decimal conversionFactor = 25.4M;
                metricMostRecentMeasure =
                    decimalImperialValue * conversionFactor;
            }

            return metricMostRecentMeasure;
        }

        public decimal ImperialValue()
        {
            decimal imperialMostRecentMeasure;

            if (unitsToUse == Units.Imperial)
            {
                imperialMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            }
        }
    }
}
```
```