```
{
    String file = Constant.TRAINED_NETWORK_FILE;

    EncogPersistedCollection encog =
        new EncogPersistedCollection(file, FileMode.Open);

    DataNormalization norm =
        (DataNormalization)encog.Find(
        Constant.NORMALIZATION_NAME);
    if (norm == null)
    {
        app.WriteLine(
            "Can't find normalization resource: "
            + Constant.NORMALIZATION_NAME);
        return null;
    }

    return norm;
}
```

```
public int DetermineTreeType(
    OutputEquilateral eqField, INeuralData output)
{
    int result = 0;

    if (eqField != null)
    {
        result = eqField.Equilateral.Decode(output.Data);
    }
    else
    {
        double maxOutput = double.NegativeInfinity;
        result = -1;

        for (int i = 0; i < output.Count; i++)
        {
            if (output.Data[i] > maxOutput)
            {
                maxOutput = output.Data[i];
                result = i;
            }
        }
    }

    return result;
}
```