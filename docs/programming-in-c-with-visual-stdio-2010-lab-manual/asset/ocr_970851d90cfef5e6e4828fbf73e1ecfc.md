+   4. Remove the GetRawData method from the MeasureLengthDevice class.

+   5. Remove the GetMeasurements method from the MeasureLengthDevice class.

+   6. Remove the fields in the following table from the MeasureLengthDevice class.

| Name | Type | Accessor |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

+   7. Modify the constructor to set the measurementType field to DeviceType.LENGHT.

+   8. Modify the MetricValue method signature to indicate that it overrides the abstract method in the base class.

+   9. Modify the ImperialValue method signature to indicate that it overrides the abstract method in the base class.

+   10. In the MeasureMassDevices.cs file, modify the declaration of the MeasureMassDevice class so that it inherits from the MeasureDataDevice class.

+   11. Remove the StartCollecting method from the MeasureMassDevice class.

+   12. Remove the StopCollecting method from the MeasureMassDevice class.

+   13. Remove the GetRawData method from the MeasureMassDevice class.

+   14. Remove the GetMeasurements method from the MeasureMassDevice class.

+   15. Remove the fields in the following table from the MeasureMassDevice class.

| Name | Type | Accessor |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |