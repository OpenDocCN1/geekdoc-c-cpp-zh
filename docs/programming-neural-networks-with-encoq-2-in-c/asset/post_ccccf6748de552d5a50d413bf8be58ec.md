
if (this.altitude<0)
this.altitude = 0;
}

In addition to the simulation code, the **LanderSimulator** also provides two utility functions. The first calculates the score. It should only be called after the spacecraft has landed. This method is shown here.

```
public int Score()
{
 return (int)((this.Fuel * 10)
 + this.Seconds + (this.Velocity * 1000));
}
```

The **Score** method implements Equation 8.1. As you can see it uses **fuel**, **seconds** and **velocity** to calculate the score, according to the earlier equation.

Additionally, a method is provided to determine if the spacecraft is still flying. If the altitude is greater than zero, it is still flying.

```
public bool Flying
{
 get
 {
 return (this.Altitude > 0);
 }
}
```

In the next section we will see how the neural network actually flies the spacecraft and is given a score.

## Calculating the Score

The **PilotScore** class implements the code necessary for the neural network to fly the spacecraft. This class also calculates the final score after the craft has landed. This class is shown in Listing 8.2.

## Listing 8.2: Calculating the Lander Score

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks;

namespace Encog.Examples.Lunar
{
    public class PilotScore : ICalculateScore
    {
        private IExampleInterface app;

        public PilotScore(IExampleInterface app)
        {
            this.app = app;
        }

        public double CalculateScore(BasicNetwork network)
        {
            NeuralPilot pilot = new NeuralPilot(
                this.app, network, false);
            return pilot.ScorePilot();
        }

        public bool ShouldMinimize
        {
            get
            {
                return false;
            }
        }
    }
}
```

As you can see from the following line, the **PilotScore** class implements the **ICalculateScore** interface.

```
public class PilotScore : ICalculateScore
{
```

The **ICalculateScore** interface is used by both Encog simulated annealing and genetic algorithms. It is used to determine how effective a neural network is at solving the given problem. A low score could be either bad or good, depending on the problem.

The ICalculateScore interface requires one method and a property. This method is named CalculateScore. This method accepts a neural network and returns a double that represents the score of the network.

```
public double CalculateScore(BasicNetwork network)
{
    NeuralPilot pilot = new NeuralPilot(
        this.app, network, false);
    return pilot.ScorePilot();
}
```

The property returns a value to indicate if the score should be minimized.

```
public bool ShouldMinimize
{
    get
    {
        return false;
    }
}
```

For this example we would like to maximize the score. As a result the ShouldMinimize property returns false.

## Flying the Spacecraft

In this section we will see how the neural network actually flies the spacecraft. The neural network will be fed environmental information, such as fuel remaining, altitude and current velocity. The neural network will then output a single value that will indicate if the neural network wishes to thrust. The NeuralPilot class performs this flight. You can see the NeuralPilot class in Listing 8.3.

## Listing 8.3: Flying the Spacecraft

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Normalize;
using Encog.Normalize.Input;
using Encog.Normalize.Output;
using Encog.Neural.Data;

namespace Encog.Examples.Lunar
{
    public class NeuralPilot
    {
        private BasicNetwork network;
        private DataNormalization norm;
        private bool track;
        private IExampleInterface app;

        public NeuralPilot(IExampleInterface app,
            BasicNetwork network, bool track)
        {
            IInputField fuelIN;
            IInputField altitudeIN;
            IInputField velocityIN;

            this.track = track;
            this.network = network;
            this.app = app;

            norm = new DataNormalization();
            norm.AddInputField(fuelIN = new BasicInputField());
            norm.AddInputField(altitudeIN =
                new BasicInputField());
            norm.AddInputField(velocityIN =
                new BasicInputField());
            norm.AddOutputField(
                new OutputFieldRangeMapped(fuelIN, -0.9, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(altitudeIN, -0.9, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(velocityIN, -0.9, 0.9));
            fuelIN.Max = 200;
            fuelIN.Min = 0;
            altitudeIN.Max = 10000;
            altitudeIN.Min = 0;
            velocityIN.Min = -LanderSimulator.TERMINAL_VELOCITY;
            velocityIN.Max = LanderSimulator.TERMINAL_VELOCITY;
        }

        public int ScorePilot()
        {
            LanderSimulator sim = new LanderSimulator();
            while (sim.Flying)
            {
                double[] data = new double[3];
                data[0] = sim.Fuel;
                data[1] = sim.Altitude;
                data[2] = sim.Velocity;

                INeuralData input =
                    this.norm.BuildForNetworkInput(data);
                INeuralData output = this.network.Compute(input);
                double value = output.Data[0];

                bool thrust;

                if (value > 0)
                {
                    thrust = true;
                    if (track)
                        app.WriteLine("THRUST");
                }
                else
                    thrust = false;

                sim.Turn(thrust);
                if (track)
                    app.WriteLine(sim.Telemetry());

                return (sim.Score());
            }
        }
    }
}
```

The NeuralPilot constructor sets up the pilot to fly the spacecraft. The constructor is passed a network to fly the spacecraft, as well as a Boolean that indicates if telemetry should be tracked to the screen.

```
public NeuralPilot(
    BasicNetwork network, bool track) {
```

The constructor begins by setting up a DataNormalization object. The following field types are defined as local variables:

```
public NeuralPilot(IExampleInterface app,
    BasicNetwork network, bool track)
{
    IInputField fuelIN;
    IInputField altitudeIN;
    IInputField velocityIN;
```

We save the operating parameters. The track variable is saved to the instance level so that the program will later know if it should display telemetry.

```
this.track = track;
this.network = network;
```

In the last chapter we used normalization to transform a raw CSV file into a normalized CSV file. In this chapter we will use normalization in “real-time”. To do this, we begin by creating a normalization object.

```
this.app = app;
norm = new DataNormalization();
```

The neural pilot will have three input neurons and one output neuron. These three input neurons will communicate the following three fields to the neural network.

- Current fuel level
- Current altitude
- Current velocity

These three input fields will produce one output field that indicates if the neural pilot would like to fire the thrusters.

To normalize these three fields, you define them as three **BasicInputField** objects. These fields are then added to the normalization class.

```
norm.AddInputField(fuelIN = new BasicInputField());
norm.AddInputField(altitudeIN = new BasicInputField());
norm.AddInputField(velocityIN = new BasicInputField());
```

We use the **BasicInputField** because these fields are very simple; we will provide the data. The data are not coming from a CSV file, an array, or some other more complex structure. We will simply place the raw values directly into the input fields.

We also add three output fields. Recall from the previous chapter, that input and output fields are a matter of perspective. These three “output fields" are simply the output from the normalization. They will be the "input" to the neural network.

All three fields are normalized using the **OutputFieldRangeMapped** object. This will map the raw data into the ranges specified here. In this case it will be between -0.9 and +0.9.

```
norm.AddOutputField(
    new OutputFieldRangeMapped(fuelIN, -0.9, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(altitudeIN, -0.9, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(velocityIN, -0.9, 0.9));
```

We must also set the minimum and maximum raw data values for each of the three fields. This allows the normalization object to know how their true range so that they can be mapped. In this last chapter, this was done automatically. However, because we don't have all of the training data up front, and we are training in "real time", we must make some estimate of the minimum and maximum raw data values.

```
fuelIN.Max = 200;
fuelIN.Min = 0;
altitudeIN.Max = 10000;
altitudeIN.Min = 0;
velocityIN.Min = -LanderSimulator.TERMINAL_VELOCITY;
velocityIN.Max = LanderSimulator.TERMINAL_VELOCITY;
```

For this example, the primary purpose of flying the spacecraft is to receive a score. The **ScorePilot** method calculates this score. It will simulate a flight from the point that the spacecraft is dropped from the orbiter to the point that it lands. The **ScorePilot** method calculates this score.

```
public int ScorePilot()
 {
```

This method begins by creating a **LanderSimulator** object. This object will simulate the very simple physics used by this program.

```
LanderSimulator sim = new LanderSimulator();
```
