# Processing the Boltzmann Machine

The Boltzmann machine is actually processed by the Execute method. This method is shown here.

```
public void Execute(IExampleInterface app)
{
```

First, we create a Boltzmann machine using the BoltzmannPattern.

```
this.app = app;
BoltzmannPattern pattern = new BoltzmannPattern();
pattern.InputNeurons = NEURON_COUNT;
BasicNetwork network = pattern.Generate();
BoltzmannLogic logic = (BoltzmannLogic)network.Logic;
```

We create the cities, and calculate the weights, as previously discussed.

```
CreateCities();
CalculateWeights(network);
```

We set the starting temperature to 100.

```
logic.Temperature = 100;
```

We will loop until the network settles on a valid tour.

```
do
{
```

The EstablishEquilibrium method is called to perform one cycle of annealing. The weights are randomized according to the decreasing temperature.

```
logic.EstablishEquilibrium();
```

Display the current statistics on the temperature and tour components. The temperature is decreased by one percent.

```
app.WriteLine(logic.Temperature + " : " +
DisplayTour(logic.CurrentState));
logic.DecreaseTemperature(0.99);
}
while (!IsValidTour(logic.CurrentState));
```

This process continues until a valid tour is found.