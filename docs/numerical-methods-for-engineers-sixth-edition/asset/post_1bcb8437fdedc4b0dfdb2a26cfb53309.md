
## Mathematical Modeling and Engineering Problem Solving

Knowledge and understanding are prerequisites for the effective implementation of any tool. No matter how impressive your tool chest, you will be hard-pressed to repair a car if you do not understand how it works.

This is particularly true when using computers to solve engineering problems. Although they have great potential utility, computers are practically useless without a fundamental understanding of how engineering systems work.

This understanding is initially gained by empirical means—that is, by observation and experiment. However, while such empirically derived information is essential, it is only half the story. Over years and years of observation and experiment, engineers and scientists have noticed that certain aspects of their empirical studies occur repeatedly. Such general behavior can then be expressed as fundamental laws that essentially embody the cumulative wisdom of past experience. Thus, most engineering problem solving employs the two-pronged approach of empiricism and theoretical analysis (Fig. 1.1).

It must be stressed that the two prongs are closely coupled. As new measurements are taken, the generalizations may be modified or new ones developed. Similarly, the generalizations can have a strong influence on the experiments and observations. In particular, generalizations can serve as organizing principles that can be employed to synthesize observations and experimental results into a coherent and comprehensive framework from which conclusions can be drawn. From an engineering problem-solving perspective, such a framework is most useful when it is expressed in the form of a mathematical model.

The primary objective of this chapter is to introduce you to mathematical modeling and its role in engineering problem solving. We will also illustrate how numerical methods figure in the process.

### 1.1 A SIMPLE MATHEMATICAL MODEL

A mathematical model can be broadly defined as a formulation or equation that expresses the essential features of a physical system or process in mathematical terms. In a very general sense, it can be represented as a functional relationship of the form

```
Dependent variable = f( independent variables , parameters, forcing functions ) (1.1)
```

![](img/fc7b42e05f5134f23c6670046af93d32_33_0.png)

FIGURE 1.1 The engineering problem-solving process.

where the dependent variable is a characteristic that usually reflects the behavior or state of the system; the independent variables are usually dimensions, such as time and space, along which the system's behavior is being determined; the parameters are reflective of the system's properties or composition; and the forcing functions are external influences acting upon the system.

The actual mathematical expression of Eq. (1.1) can range from a simple algebraic relationship to large complicated sets of differential equations. For example, on the basis of his observations, Newton formulated his second law of motion, which states that the time rate of change of momentum of a body is equal to the resultant force acting on it. The mathematical expression, or model, of the second law is the well-known equation

```
F = ma
```

where F = net force acting on the body (N, or kg m/s^2), m = mass of the object (kg), and a = its acceleration (m/s^2).

The second law can be recast in the format of Eq. (1.1) by merely dividing both sides by m to give

```
a = \frac{F}{m} \tag{1.3}
```

where \(a =\) the dependent variable reflecting the system's behavior, \(F =\) the forcing function, and \(m =\) a parameter representing a property of the system. Note that for this simple case there is no independent variable because we are not yet predicting how acceleration varies in time or space.

Equation (1.3) has several characteristics that are typical of mathematical models of the physical world:

- 1. It represents a natural process or system in mathematical terms.
- 2. It represents an idealization and simplification of reality. That is, the model ignores negligible details of the natural process and focuses on its essential manifestations. Thus, the second law does not include the effects of relativity that are of minimal importance when applied to objects and forces that interact on or about the earth's surface at velocities and on scales visible to humans.
- 3. Finally, it yields reproducible results and, consequently, can be used for predictive purposes. For example, if the force on an object and the mass of an object are known, Eq. (1.3) can be used to compute acceleration.

Because of its simple algebraic form, the solution of Eq. (1.2) can be obtained easily. However, other mathematical models of physical phenomena may be much more complex, and either cannot be solved exactly or require more sophisticated mathematical techniques than simple algebra for their solution. To illustrate a more complex model of this kind, Newton's second law can be used to determine the terminal velocity of a free-falling body near the earth's surface. Our falling body will be a parachutist (Fig. 1.2). A model for this case can be derived by expressing the acceleration as the time rate of change of the velocity (\(dv/dt\)) and substituting it into Eq. (1.3) to yield

```
\frac{dv}{dt} = \frac{F}{m} \tag{1.4}
```

where \(v =\) velocity (m/s) and \(t =\) time (s). Thus, the mass multiplied by the rate of change of the velocity is equal to the net force acting on the body. If the net force is positive, the object will accelerate. If it is negative, the object will decelerate. If the net force is zero, the object's velocity will remain at a constant level.

Next, we will express the net force in terms of measurable variables and parameters. For a body falling within the vicinity of the earth (Fig. 1.2), the net force is composed of two opposing forces: the downward pull of gravity \(F_D\) and the upward force of air resistance \(F_U\):

```
F = F_D + F_U \tag{1.5}
```

If the downward force is assigned a positive sign, the second law can be used to formulate the force due to gravity, as

```
F_D = mg \tag{1.6}
```

where \(g =\) the gravitational constant, or the acceleration due to gravity, which is approximately equal to \(9.8 \text{ m/s}^2\).

![](img/fc7b42e05f5134f23c6670046af93d32_34_0.png)

**FIGURE 1.2** Schematic diagram of the forces acting on a falling parachutist. \(F_D\) is the downward force due to gravity, \(F_U\) is the upward force due to air resistance.

Air resistance can be formulated in a variety of ways. A simple approach is to assume that it is linearly proportional to velocity and acts in an upward direction, as in

```
F_U = -cv
```

where c = a proportionality constant called the drag coefficient (kg/s). Thus, the greater the falling velocity, the greater the upward force due to air resistance. The parameter c accounts for properties of the falling object, such as shape or surface roughness, that affect air resistance. For the present case, c might be a function of the type of jumpsuit or the orientation used by the parachutist during free-fall.

The net force is the difference between the downward jump force and upward force. Therefore, Eqs. (1.4) through (1.7) can be combined to yield

```
dv/dt = (mg - cv) / m
```

or simplifying the right side,

```
dv/dt = g - (c/m)v
```

Equation (1.9) is a model that relates the acceleration of a falling object to the forces acting on it. It is a differential equation because it is written in terms of the differential rate of change (dv/dt) of the variable that we are interested in predicting. However, in contrast to the solution of Newton's second law in Eq. (1.3), the exact solution of Eq. (1.9) for the velocity of the falling parachutist cannot be obtained using simple algebraic manipulation. Rather, more advanced techniques such as those of calculus, must be applied to obtain an exact or analytical solution. For example, if the parachutist is initially at rest (v = 0 at t = 0), calculus can be used to solve Eq. (1.9) for

```
v(t) = (gm/c) * (1 - e^(-(c/m)t))
```

Note that Eq. (1.10) is cast in the general form of Eq. (1.1), where v(t) = the dependent variable, t = the independent variable, c and m = parameters, and g = the forcing function.

### EXAMPLE 1.1 Analytical Solution to the Falling Parachutist Problem

Problem Statement. A parachutist of mass 68.1 kg jumps out of a stationary hot air balloon. Use Eq. (1.10) to compute velocity prior to opening the chute. The drag coefficient is equal to 12.5 kg/s.

Solution. Inserting the parameters into Eq. (1.10) yields

```
v(t) = (9.8(68.1) / 12.5) * (1 - e^(-(12.5/68.1)t)) = 53.39(1 - e^(-0.18355t))
```

which can be used to compute
