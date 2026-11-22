Also notice that the parameters of the count-controlled loop are ordered differently. For the pseudocode, the loop parameters are specified as start, finish, step. For MATLAB, the parameters are ordered as start:step:finish.

The following MATLAB M-file can now be developed directly from the pseudocode in Fig. 2.7. Type it into the MATLAB Editor/Debugger:

```
g=9.8;
m=input('mass (kg): ');
cd=12.5;
ti=0;
tf=2;
vi=0;
dt=0.1;
t = ti;
v = vi;
h = dt;
while (1)
    t = t + dt > tf
    h = tf - t;
end
dvdt = g - ( cd / m ) * v;
v = v + dvdt * h;
t = t + h;
if t >= tf, break, end
end
disp('velocity (m/s) :')
disp(v)
```

Save this file as numpara.m and return to the command mode and run it by entering: numpara. The following output should result:

```
mass (kg): 100
velocity (m/s):
17.4381
```

As a final step in this development, let us take the above M-file and convert it into a proper function. This can be done in the following M-file based on the pseudocode from Fig. 2.7

```
function yy = euler(dt,ti,tf,yi,m,cd)
t = ti;
y = yi;
h = dt;
while (1)
    if t + dt > tf
        h = tf - t;
    end
    dydt = dy(t, y, m, cd);
y = y + dydt * h;
t = t + h;
if t >= tf, break, end
end
YY = y;
```