
![](img/ec6a40196ba6c0ab28d228afc7eab7d9_170_0.png)

Figure 10.7 The double pendulum.

Use Python to plot phase solutions, \(\theta_1\) against \(\theta_2\), for the following parameter values:

- (i) \(g = 9.8, m_1 = m_2 = 1, L_1 = 1.5, L_2 = 1.5, \theta_1(0) = 0.5, \dot{\theta}_1 = 1.5, \theta_2 = 0, \dot{\theta}_2 = 0;\)
- (ii) \(g = 9.8, m_1 = m_2 = 1, L_1 = 6, L_2 = 1, \theta_1(0) = 0.5, \dot{\theta}_1 = 1.5, \theta_2 = 0, \dot{\theta}_2 = 0.\)

Vary the initial conditions for \(\dot{\theta}_1\) slightly and run the simulations for parts (a) and (b) again. Give a physical interpretation of the results.

Solutions to the Exercises may be found here:

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

## FURTHER READING

- [1] Ashby, D. (2011). Electrical Engineering 101: Everything You Should Have Learned in School but Probably Didn't. Newnes, Boston.
- [2] Borresen, J. and Lynch, S. (2002). Further investigation of hysteresis in Chua's circuit. International Journal of Bifurcation and Chaos **12**(1), 129–134.
- [3] Bunnell, B. and Najia, S. (2020). Mechanical Engineering for Makers: A Hands-on Guide to Designing and Making Physical Things. Make Community, LLC, Santa Rosa.
- [4] Chua, L. (1971). Memristor-missing circuit element. IEEE Transactions on Circuit Theory. CT18, 507-519.
- [5] Hambly, A. (2017). Electrical Engineering: Principles and Applications. Pearson, London.
- [6] Huber, M. (2013). The Beginners Guide to Engineering: Mechanical Engineering. Create Space Independent Publishing Platform. Amazon.com.
- [7] Kovacic, I. and Brennan, M.J., eds. (2011), The Duffing Equation: Nonlinear Oscillators and their Behavior. Wiley, New York.
- [8] Madan, R.N. (1993). Chua's Circuit: A Paradigm for Chaos. World Scientific, Singapore.
- [9] Milhaleea, B. and Lynch, S. (2021) Investigations on dynamical stability in 3D quadrupole ion traps. Applied Sciences, 11, 2938.
- [10] Moon, F.C. and Holmes, P.J. (1979) A magnetoelastic strange attractor, Journal of Sound and Vibration, 65, 276-296.
- [11] Strukov, D.B., Snider, G.S., Stewart, D.R., et al. (2008). The missing memristor found. Nature. 453, 80-83.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_172_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Fractals and Multifractals

Fractals were introduced in Section 1.3 of this book using the turtle library. In this chapter, the reader is shown how to plot fractals using matplotlib. The fractal dimension is defined and calculated for simple fractals. The reader is then introduced to the box-counting technique used to compute the fractal dimension of images. Next is an introduction to multifractals, computing their multifractal spectra of dimensions, and looking at applications in the real world. The chapter ends with the Python program for plotting the Mandelbrot set, the most famous multifractal of them all.

Ken Falconer has written a book that provides a quick introduction to fractals [3], he has also written a book considered by many to be the seminal text on fractal geometry [4]. Readers may also be interested in Mandelbrot’s book [8], and fractals on the edge of chaos [6]. Fractals are pictorial representations of chaos, and they appear in other chapters of the book. The theory and applications of multifractals are covered in [5].

### Aims and Objectives:

- To introduce fractals and fractal dimensions.
- To introduce multifractals by example.

At the end of the chapter, the reader should be able to

- plot simple fractals using matplotlib;
- compute box-counting dimensions of binary images;
- plot multifractal spectra curves;
- plot the Mandelbrot set;
- understand applications in the real world.

### 11.1 PLOTTING FRACTALS WITH MATPLOTLIB

We start with some simple definitions:

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_174_0.png)

Figure 11.1 The Koch snowflake plotted with matplotlib.

**Definition 11.1.1.** A fractal is an object that displays self-similarity under magnification and can be constructed using a simple motif.

**Definition 11.1.2.** The fractal dimension, \(D_f\) say, is given:

\(D_f = \frac{\ln N(\ell)}{-\ln \ell},\) (11.1)

where \(N\) is the number of segments of length \(\ell\).

**Definition 11.1.3.** A fractal is an object with non-integer fractal dimension.

**Example 11.1.1.** Use matplotlib to plot the Koch snowflake and determine the dimension of the fractal object.

**Solution.** Program_11a.py is used to plot the Koch snowflake, see Figure 11.1. Notice that it has the crude structure of a snowflake in nature. The fractal dimension of the Koch snowflake is

\(D_{\text{Koch}} = \frac{\ln 4}{-\ln \frac{1}{3}} = 1.2619.\)

```
# Program_11a.py: The Koch Snowflake.
import numpy as np
import matplotlib.pyplot as plt
from math import floor
def Koch_Curve(k , angtri , xstart , ystart):
n_lines , h = 4**k , 3**(-k)
x, y, x[0],y[0] = [0]*(n_lines+1),[0]*(n_lines+1) , xstart , ystart
segment=[0] * n_lines
angle=[0, np.pi/3, -np.pi/3, 0]
for i in range(n_lines):
    m , ang = i , angtri
    for j in range(k):
        segment[j] = np.mod(m, 4)
        m = floor(m / 4)
    ang = ang + angle[segment[j]]
    x[i+1] = x[i]+h*np.cos(ang)
    y[i+1] = y[i]+h*np.sin(ang)
plt.axis("equal")
plt.plot(x,y)
k = 6 # Plot the three sides.
Koch_Curve(k , np.pi/3,0,0)
Koch_Curve(k , -np.pi/3 , 0.5 , 0.866)
Koch_Curve(k , np.pi , 1 , 0)
```

**Example 11.1.2.** Use matplotlib to plot the Sierpinski triangle using the chaos game and determine the dimension of the fractal object.

**Solution.** The rules of the chaos game are very simple. Consider an equilateral triangle with vertices A, B and C, as depicted in Figure 11.2(a). Start with an initial point x0 somewhere inside the triangle.

- Step 1. Cast an ordinary cubic die with six faces.
- Step 2. If the number is either 1 or 2, move half way to the point A and plot a point.
- Step 3. Else, if the number is either 3 or 4, move half way to the point B and plot a point.
- Step 4. Else, if the number is either 5 or 6, move half way to the point C and plot a point.
- Step 5. Starting with the new point generated in Step 2, return to Step 1.

The die is cast again and again to generate a sequence of points {x0, x1, x2, x3...}. As with the other fractals considered here, the mathematical fractal would consist of an infinite number of points. In this way, a chaotic attractor is formed, as depicted in Figure 11.2(b).

Program_11b.py is used to plot the Sierpinski triangle, see Figure 11.2. The fractal dimension of the Sierpinski triangle is

\(D_{\text{Sierp}} = \frac{\ln 3}{-\ln \frac{1}{2}} = 1.5850.\)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_176_0.png)

Figure 11.2 (a) The triangle used in the chaos game. (b) The Sierpinski triangle plotted using the chaos game.

```
# Program_11b.py: The Sierpinski triangle and the chaos game.
import matplotlib.pyplot as plt
from random import random, randint
import numpy as np

def midpoint(P, Q):
    return (0.5*(P[0] + Q[0]), 0.5*(P[1] + Q[1]))

# The three vertices A,B,C.
vertices = [(0, 0), (2, 2*np.sqrt(3)), (4, 0)]
iterates = 100000
x, y = [0]*iterates, [0]*iterates
x[0], y[0] = random(), random()
for i in range(1, iterates):
    k = randint(0, 2)
    x[i], y[i] = midpoint(vertices[k], (x[i-1], y[i-1]))

#fig, ax = plt.subplots(figsize=(6, 6))
#ax.scatter(x, y, color='k', s=0.1)
#ax.axis('off')
fig=plt.figure()
plt.scatter(x , y , s = 0.001 , c = "r")
plt.axis("off")
plt.axis("equal")
plt.savefig("Sierpinski.png" , dpi = 400)
plt.show()
```

**Example 11.1.3.** Use matplotlib to plot the Barnsley fern fractal.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_177_0.png)

Figure 11.3 The Barnsley fern fractal. The fractal resembles a fern in nature.

**Solution.** Program_11c.py is used to plot the Barnsley fern fractal, see Figure 11.3. Notice that it has the crude structure of a fern in nature. For details of the transformations required to obtain the fractal, readers are directed to Barnsley's excellent book, Fractals Everywhere [1].

```
# Program_11c.py: The Barnsley fern fractal.
import matplotlib.pyplot as plt
import random
x , y , N_Iterations = [0], [0], 80000
idx = 0
for i in range(1, N_Iterations):
    r = random.randint(1, 100)
    # Four transformations.
    if r==1:
        x.append(0)
        y.append(0.2 * y[idx]-0.12)
    if r >= 2 and r < 84:
        x.append(0.845 * x[idx] + 0.035 * y[idx])
        y.append(-0.035 * x[idx] + 0.82 * y[idx] +1.6)
    if r>= 85 and r< 93:
        x.append(0.2 * x[idx] - 0.31 * y[idx])
        y.append(0.255 * x[idx] + 0.245*(y[idx])+0.29)
    if r > 93:
        x.append(-0.15 * x[idx] + 0.24 * y[idx])
        y.append(0.25 * x[idx] + 0.2 * y[idx] + 0.68)
```
