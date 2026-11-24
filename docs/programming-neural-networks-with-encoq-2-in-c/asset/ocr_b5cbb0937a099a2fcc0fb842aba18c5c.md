# Simulating the Lander

First, we need a class that will simulate the “physics” of lunar landing. I use the term physics very loosely. The purpose of this example is more on how a neural network adapts to an artificial environment, than any sort of realistic physical simulation.

All of the physical simulation code is contained in the LanderSimulator class. This class is shown in Listing 8.1.

# Listing 8.1: Simulating the Lander

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util;

namespace Encog.Examples.Lunar
{
    public class LanderSimulator
    {
        public const double GRAVITY = 1.62;
        public const double THRUST = 10;
        public const double TERMINAL_VELOCITY = 40;

        public int Fuel { get; set; }
        public int Seconds { get; set; }
        public double Altitude { get; set; }
        public double Velocity { get; set; }

        public LanderSimulator()
        {
            this.Fuel = 200;
            this.Seconds = 0;
            this.Altitude = 10000;
            this.Velocity = 0;
        }

        public void Turn(bool thrust)
        {
            this.Seconds++;
            this.Velocity -= GRAVITY;
            this.Altitude += this.Velocity;
        }
```