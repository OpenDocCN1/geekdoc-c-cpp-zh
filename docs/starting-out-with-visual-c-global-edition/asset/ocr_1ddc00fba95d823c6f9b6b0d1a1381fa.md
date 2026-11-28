Step 7: Save the project. Then, press on the keyboard or click the Start Debugging button on the toolbar to compile and run the application. When the application runs, click the Toss Five Times button and view the results. Figure 9-12 shows an example of the application's output. Click the button as many times as you wish to see different, random results. Click the Exit button when you are finished.

# Figure 9-12 Example output of the Coin Toss application

![](bbox=[0.414, 0.236, 0.642, 0.382])

# Program 9-1 Completed code for the Coin.cs file in the Coin Toss application

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6
7 namespace Coin_Toss
8 {
9     class Coin
10    {
11        // Field to represent the side facing up:
12        private string sideUp;
13        Random rand = new Random();
14
15        // Constructor
16        public Coin()
17        {
18            sideUp = "Heads";
19        }
20
21        // The toss method simulates tossing the coin.
22        public void Toss()
23        {
24            // Create a Random object.
25            //Random rand = new Random();
26
27            // Use a random number to determine
28            // the side of the coin is facing up.
29            // 0 = Heads, 1 = Tails
30            if (rand.Next(2) == 0)
31
32            sideUp = "Heads";
33
34            else
35            {
36            sideUp = "Tails";
```