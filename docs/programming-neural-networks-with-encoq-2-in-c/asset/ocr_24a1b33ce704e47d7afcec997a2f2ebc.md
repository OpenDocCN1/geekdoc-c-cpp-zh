```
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