![](bbox=[0.092, 0.1, 0.92, 0.42])

# FIGURE 9.1
Variables and properties can be used together.

# NOTE

# A Word About the Code Chronology

Objective-C has evolved over the years from the initial C-style implementation to declared properties in Objective-C 2.0. In the example code on developer.apple.com, on the web, and in other code you may run across, you will see instance variables (as described in Hour 8) as well as properties (as described in this hour). Both styles exist today, but declared properties are the preferred style moving forward. This hour basically follows the chronological evolution. The advantage of this is that you can follow the different stages of declaration syntax and see what each new stage added to improve the development process. The disadvantage of this sequence is that you see the old and no-longer-recommended styles first. They are marked as no longer recommended, but they are an important part not just of the history but also of the evolving best practices in Objective-C development.

# Reviewing Basic Variable Declarations

The most basic variable declaration consists of a type and an identifier as follows:

```
id currencyConverter;
```