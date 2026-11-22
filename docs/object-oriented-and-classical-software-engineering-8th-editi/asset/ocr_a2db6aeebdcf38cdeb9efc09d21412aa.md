# FIGURE 12.23
A Petri net representation of an elevator button (Guha, Lang, and Bassiouni, 1987). (© 1987 IEEE.)

![](bbox=[0.25, 0.09, 0.7, 0.25])

To incorporate this into the specification, additional places are needed. The elevator button for floor f is represented in the Petri net by place EB_f, 1 <= f <= m. More precisely, because there are n elevators, the place should be denoted EB_f^b with 1 <= f <= m, 1 <= b <= n. But, for the sake of simplicity of notation, the subscript e representing the elevator is suppressed. A token in EB_f denotes that the elevator button for floor f is illuminated. Because the button must be illuminated the first time the button is pressed and subsequent button presses must be ignored, this is specified using a Petri net as shown in Figure 12.23. First, suppose that button EB_f is not illuminated. Accordingly no token is in place and, because of the presence of the inhibitor arc, transition EB_f pressed is enabled. The button now is pressed. The transition fires and a new token is placed in EB_f, as shown in Figure 12.23. Now, no matter how many times the button is pressed, the combination of the inhibitor arc and the presence of the token means that transition EB_f pressed cannot be enabled. Therefore, no more than one token can ever be in place EB_f.

Furthermore, suppose that the elevator is to travel from floor g to floor f. Because the elevator is at floor g, a token is in place F_g, as shown in Figure 12.23. Transition Elevator in action is enabled and fires. The tokens in EB_f and F_g are removed, turning off button EB_f, and a new token appears in F_f, the firing of this transition removes the elevator from floor g to floor f.

This motion from floor g to floor f cannot take place instantaneously. To handle this and similar issues, such as the physical impossibility for a button to illuminate at the very instant it is pressed, timing must be added to the Petri net model. That is, whereas in classical Petri net theory, transitions are instantaneous, in practical situations, such as the elevator problem case study, timed Petri nets [Cooolahan and Roussopoulos, 1983] are needed to associate a nonzero time with a transition.

# Second Constraint

Each floor, except the first floor and top floor, has two buttons, one to request an up-elevator and one to request a down-elevator. These buttons illuminate when pressed. The illumination is canceled when an elevator visits the floor and then moves in the desired direction.

The floor buttons are represented by places FB_i^u and FB_i^d representing the buttons for requesting up- and down-elevators, respectively. More precisely, floor 1 has a button FB_1^u, floor m has a button FB_m^d, and the intermediate floors each have two buttons, FB_i^u and FB_i^d, 1 < i < m. The situation when an elevator reaches floor f from