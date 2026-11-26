# # Integrating differential equations

> > If a non-negative quantity was so small that it is smaller than any given one, then it certainly could not be anything but zero.
> > Leonhard Euler.

In this chapter we discuss how to numerically integrate differential equations: we consider the basic example of a harmonic oscillator. When introducing the different methods of numeric integration we focus on how to control the systematic error due to the discretization of the time interval. In particular, we consider the simple and basic methods of Euler and of Euler-Cromer. We analyze their merits and limitations. We learn how to organize data inside a construct of the type `struct`. We discuss a code that solves numerically the equations of motion of a harmonic oscillator.

In this chapter we discuss concepts that are particularly important: the numeric integration of differential equations is fundamental to study many physical, chemical, biological and geological phenomena, and to analyze static structures and electronic circuits.

# ## 9.1 The harmonic oscillator

We are now ready to discuss a first, rather easy, yet very important application of scientific programming, namely the harmonic oscillator. We examine how to numerically integrate its equations of motion. We discuss a number of potential problems and difficulties: this helps us to approach this discussion on numerical integration. First of all, we introduce the