```
```csharp
EncogPersistedCollection encog =
new EncogPersistedCollection(
Constant.TRAINED_NETWORK_FILE, FileMode.CreateNew);
encog.Add(Constant.NORMALIZATION_NAME, norm);
}

public void Train(bool useGUI)
{
TrainNetwork program = new TrainNetwork(this.app);
program.Train(useGUI);
}

public void PerformEvaluate()
{
Evaluate evaluate = new Evaluate(this.app);
evaluate.PerformEvaluate();
}

public void Execute(IExampleInterface app)
{
this.app = app;
if (app.Args.Length < 1)
{
app.WriteLine(
"Usage: ForestCover [generate [e/o]/train/traingui/evaluate] ");
else
{
Logging.StopConsoleLogging();
if (String.Compare(
app.Args[0], "generate", true) == 0)
{
if (app.Args.Length < 2)
{
app.WriteLine("When using generate, you
must specify an 'e' or an 'o' as the second parameter.");
}
else
{
bool useOneOf;
if (String.Compare(app.Args[1],
"e", true) == 0)
useOneOf = false;
else
useOneOf = true;
```
```