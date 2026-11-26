```
/**********************************************************************/
/* THE PROTOTYPES */

int main(void) {
    double x0, v0, dt, omega2, totalTime, energy0, energy1;
    long int numberOfSteps, algorithm, i;
    struct phaseSpace xAndV;

/* The symbols # help gnuplot, for instance, */
/* or help us when using a filter to eliminate */
/* the lines which are not needed when we plot the data */

printf("# Harmonic oscillator integration\n");
printf("#v1.1, June 1, 2013\n");

/* We use this myRead to avoid some code */

totalTime =
    myReadDouble (
        "Enter the total integration time");
algorithm =
    myReadLong("Insert 0 for Euler, 1 for Euler-Cromer");
dt = myReadDouble ("Enter dt");
x0 = myReadDouble ("Enter x0");
v0 = myReadDouble ("Enter v0");
omega2 = myReadDouble ("Enter omega2");

/* We explicitly perform the cast, to keep */
/* things under control */

numberOfSteps = (long int)(totalTime/dt);
printf("# dt = %g total time = %g\n",
    dt, totalTime);
printf("# omega2 = %g number of steps = %d\n",
    omega2, numberOfSteps);

/* A function without any side effects. What is changed */
/* is changed with a return statement */

xAndV = *initHarmonicOscillator(x0, v0);
printf("# Initial conditions x0 = %g v0 = %g\n",
    xAndV.x, xAndV.v);
energy0 = energy(omega2, &xAndV);
printf("# The energy at time t = 0 is %g\n", energy0);
if (algorithm == EULER) {
    printf("# Using the Euler algorithm\n");
```