```
```csharp
{
    ExampleInfo info = new ExampleInfo(
        typeof(XORResilient),
        "xor-rprop",
        "XOR Operator with Resilient Propagation",
        "Use RPROP to learn the XOR operator.");
    return info;
}

/// <summary>
/// Input for the XOR function.
/// </summary>
public static double[][] XOR_INPUT = {
    new double[2] { 0.0, 0.0 },
    new double[2] { 1.0, 0.0 },
    new double[2] { 0.0, 1.0 },
    new double[2] { 1.0, 1.0 } };

/// <summary>
/// Ideal output for the XOR function.
/// </summary>
public static double[][] XOR_IDEAL = {
    new double[1] { 0.0 },
    new double[1] { 1.0 },
    new double[1] { 1.0 },
    new double[1] { 0.0 } };

/// <summary>
/// Program entry point.
/// </summary>
/// <param name="args">Not used.</param>
public void Execute(IExampleInterface app)
{
    BasicNetwork network = new BasicNetwork();
    network.AddLayer(new BasicLayer(
        new ActivationSigmoid(), true, 2));
    network.AddLayer(new BasicLayer(
        new ActivationSigmoid(), true, 6));
    network.AddLayer(new BasicLayer(
        new ActivationSigmoid(), true, 1));
    network.Structure.FinalizeStructure();
    network.Reset();

    INeuralDataSet trainingSet =
        new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);
```
```