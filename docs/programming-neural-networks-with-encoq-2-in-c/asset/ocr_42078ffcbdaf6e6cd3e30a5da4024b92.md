```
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
```