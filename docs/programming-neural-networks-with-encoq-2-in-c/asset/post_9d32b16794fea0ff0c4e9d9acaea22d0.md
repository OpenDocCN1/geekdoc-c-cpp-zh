
```
alpha2 = ((double)n2 / NUM_CITIES)
    * 2 * Math.PI;
x1 = Math.Cos(alpha1);
y1 = Math.Sin(alpha1);
x2 = Math.Cos(alpha2);
y2 = Math.Sin(alpha2);
distance[n1][n2] = Math.Sqrt(
    Sqr(x1 - x2) + Sqr(y1 - y2));
}
    }
}
```

```
public bool IsValidTour(BiPolarNeuralData data)
{
    int cities, stops;

    for (int n1 = 0; n1 < NUM_CITIES; n1++)
    {
        cities = 0;
        stops = 0;
        for (int n2 = 0; n2 < NUM_CITIES; n2++)
        {
            if (data.GetBoolean(n1 * NUM_CITIES + n2))
            {
                if (++cities > 1)
                    return false;
            }

            if (data.GetBoolean(n2 * NUM_CITIES + n1))
            {
                if (++stops > 1)
                    return false;
            }
        }

        if ((cities != 1) || (stops != 1))
            return false;
    }

    return true;
}
```

```
public double LengthOfTour(BiPolarNeuralData data)
{
    double result;
    int n1, n2, n3;

    result = 0;
    for (n1 = 0; n1 < NUM_CITIES; n1++)
    {
        for (n2 = 0; n2 < NUM_CITIES; n2++)
        {
            if (data.GetBoolean(((n1) % NUM_CITIES)
                * NUM_CITIES + n2))
                break;
        }

        for (n3 = 0; n3 < NUM_CITIES; n3++)
        {
            if (data.GetBoolean(((n1 + 1) % NUM_CITIES)
                * NUM_CITIES + n3))
                break;
        }

        result += distance[n2][n3];
    }

    return result;
}
```

```
String DisplayTour(BiPolarNeuralData data)
{
    StringBuilder result = new StringBuilder();

    int n1, n2;
    bool first;

    for (n1 = 0; n1 < NUM_CITIES; n1++)
    {
        first = true;
        result.Append("");

        for (n2 = 0; n2 < NUM_CITIES; n2++)
        {
            if (data.GetBoolean(n1 * NUM_CITIES + n2))
            {
                if (first)
                {
                    first = false;
                    result.Append(n2);
                }
                else
                    result.Append(", " + n2);
            }
        }
    }

    result.Append("");
    if (n1 != NUM_CITIES - 1)
    {
        result.Append(" -> ");
    }
    return result.ToString();
}
```

```
public void CalculateWeights(BasicNetwork network)
{
    int n1, n2, n3, n4;
    int i, j;
    int predN3, succN3;
    double weight;

    BoltzmannLogic logic = (BoltzmannLogic)network.Logic;
    for (n1 = 0; n1 < NUM_CITIES; n1++)
    {
        for (n2 = 0; n2 < NUM_CITIES; n2++)
        {
            i = n1 * NUM_CITIES + n2;
            for (n3 = 0; n3 < NUM_CITIES; n3++)
            {
                for (n4 = 0; n4 < NUM_CITIES; n4++)
                {
                    j = n3 * NUM_CITIES + n4;
                    weight = 0;
                    if (i != j)
                    {
                        predN3 = (n3 == 0
                            ? NUM_CITIES - 1 : n3 - 1);
                        succN3 = (n3 == NUM_CITIES - 1
                            ? 0 : n3 + 1);
                        if ((n1 == n3) || (n2 == n4))
                            weight = gamma;
                        else if ((n1 == predN3)
                            || (n1 == succN3))
                            weight = -distance[n2][n4];
                    }
                    logic.ThermalSynapse.WeightMatrix[i, j] = weight;
                }
            }
        }
    }
    logic.ThermalLayer.Threshold[i] =
        (-gamma / 2);
}
```

```
public void Execute(IExampleInterface app)
{
    this.app = app;
    BoltzmannPattern pattern = new BoltzmannPattern();
    pattern.InputNeurons = NEURON_COUNT;
    BasicNetwork network = pattern.Generate();
    BoltzmannLogic logic = (BoltzmannLogic)network.Logic;

    CreateCities();
    CalculateWeights(network);

    logic.Temperature = 100;
    do
    {
        logic.EstablishEquilibrium();
        app.WriteLine(logic.Temperature + " : "
            + DisplayTour(logic.CurrentState));
        logic.DecreaseTemperature(0.99);
    } while (!IsValidTour(logic.CurrentState));

    app.WriteLine("Final Length: "
        + this.LengthOfTour(logic.CurrentState));
}
```

The output from the program is as follows:

```
100.0 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
99.0 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
98.01 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
97.0299 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
96.059601 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
95.09900499 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
...
0.675048304241 : [ 8 -> [ 9 -> [ 0 -> [ 1 -> [ 2 -> [ 3 -> [ 4 -> [ 5 -> [ 6 -> [ 7]
Final Length: 6.180339887498949
```

As you can see from the above output, the temperature is slowly decreased until an optimum path through the cities is found. Many paths considered by the network are not even valid, and are shown above with blank cities, which are square brackets that do not contain numbers. The final, optimized length of the trip is shown.

## Structuring the TSP Neural Network

One of the first things we must consider is how to encode the traveling salesman problem as a neural network. We are using a Boltzmann machine, so we have a single layer of neurons. Somehow this single layer of neurons must encode a tour through 10 cities.

To do this, we will use 100 neurons. We have 10 stops and also 10 cities. We will treat the input neurons as a 10x10 grid. The rows will represent the tour stops, and the columns the cities. For one tour stop only one city will be visited. Therefore in each row, only one column should have a true (1) value, the rest should be false (-1) values.

Neurons 1 through 10 would form the first stop. As a result, only one of those neurons should have a true value. Likewise, neurons 11 through 20 will hold the second stop. Neurons 11 through 20 should have a single true neuron and the rest false. This repeats for all 100 neurons.

One very important consideration in this network configuration is that there are many invalid states for the neural network. There are several rules that define a valid neural network. They are summarized here.

- At least one neuron per row must be true.
- No more than one neuron per row can be true.
- Every row must have a unique neuron true: no multiple stops to the same city are permitted.

Checking to see that the state of the current neural network is an important part of this program.

## Implementing the Boltzmann Machine

The cities will be arranged in a circle. This allows us to determine if the Boltzmann machine has truly found the optimal path. The Boltzmann machine has no concept of a circle, or how to follow one, so the cities may just as well be randomly placed. However, if you look at the above output, you will see that the cities are visited in order, given their circular nature. The Boltzmann machine can start with any city it likes. However, if it is following an optimal path, it must visit them sequentially.

The CreateCities method creates a two dimensional array that holds the distances between the cities. This method is shown here.

```
public void CreateCities()
{
    double x1, x2, y1, y2;
    double alpha1, alpha2;
}
```

We begin by creating the two dimensional array. This array will end up being symmetrical. That is, the distance between city 1 and city 3 should be the same the other way around (the distance between city 3 and city 1). The array is a simple table. The variable distance[3][1] represents the distance between city 2 and city 0. This is because arrays are zero based.

```
this.distance = new double[NUM_CITIES][];
```

We must loop through every array element.

```
for (int n1 = 0; n1 < NUM_CITIES; n1++)
{
    this.distance[n1] = new double[NUM_CITIES];
    for (int n2 = 0; n2 < NUM_CITIES; n2++)
    {
    }
}
```

The variables alpha1 and alpha2 represent the angles of the first and second cities. To visualize how we have cities arranged in a circle, visualize the second hand sweeping through a minute. We will take the unit circle, which is 2PI radians, and divide it among the cities.

```
alpha1 = ((double)n1 / NUM_CITIES) * 2 * Math.PI;
alpha2 = ((double)n2 / NUM_CITIES) * 2 * Math.PI;
```

Now, using the trigonometric ratios we calculate the x and y coordinates of the two cities.

```
x1 = Math.Cos(alpha1);
y1 = Math.Sin(alpha1);
x2 = Math.Cos(alpha2);
y2 = Math.Sin(alpha2);
```
