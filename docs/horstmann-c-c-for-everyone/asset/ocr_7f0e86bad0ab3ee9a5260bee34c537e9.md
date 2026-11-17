For example (using the values from the table as a key), a resistor with red, violet, green, and gold bands (left to right) will have 2 as the first digit, 7 as the second digit, a multiplier of 10^5, and a tolerance of ±5%, for a resistance of 2,700 kΩ, plus or minus 5%.

# Engineering P9.29

The figure below shows a frequently used electric circuit called a “voltage divider”. The input to the circuit is the voltage v_i; The output is the voltage v_o. The output of a voltage divider is proportional to the input, and the constant of proportionality is called the “gain” of the circuit. The voltage divider is represented by the equation

G = v_o / v_i = R_2 / (R_1 + R_2)

where G is the gain and R_1 and R_2 are the resistances of the two resistors that comprise the voltage divider.

![](bbox=[0.52, 0.33, 0.68, 0.41])

Manufacturing variations cause the actual resistance values to deviate from the nominal values, as described in Exercise P9.27. In turn, variations in the resistance values cause variations in the values of the gain of the voltage divider. We calculate the nominal value of the gain using the nominal resistance values and the actual value of the gain using actual resistance values.

Write a C++ program that contains two classes, VoltageDivider and Resistor. The Resistor class is described in Exercise P9.27. The VoltageDivider class should have two data members that are objects of the Resistor class. Provide a single constructor that accepts two Resistor objects, nominal values for their resistances, and the tolerance. The class should provide public member functions to get the nominal and actual values of the voltage divider’s gain.

Write a main function for the program that demonstrates that the class works properly by displaying nominal and actual gain for ten voltage dividers each consisting of 5% resistors having nominal values R_1 = 250 Ω and R_2 = 750 Ω.

+   1. cin is an object, string is a class.
+   2. Through the substr member function and the [] operator.
+   3. As a vector<char>. As a char array.
+   4. None. The member functions will have the same effect, and your code could not have manipulated string objects in any other way.
+   5. 2 1.90
+   6. There is no member function named get_amount_due.
+   7. int get_dollars() const;
+   8. length, substr