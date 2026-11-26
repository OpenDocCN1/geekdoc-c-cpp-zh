| Number | IM2 |
| :--- | :--- |
| Label | Energy balance on PCM to find \( T_P \) |
| Input | \( m_P, C_P^S, C_P^L, h_P, A_P, t_{final}, T_{init}, T_{melt}^P, T_W(t) \) from IM1<br>The input is constrained so that \( T_{init} < T_{melt}^P \) (A13) |
| Output | \( T_P(t), 0 \le t \le t_{final} \), with initial conditions, \( T_W(t) = T_P(t) = T_{init} \) (A12),<br>and \( T_W(t) \) from IM1, such that the following governing ODE is satisfied.<br>The specific ODE depends on \( T_P \) as follows:<br>\( \frac{dT_P}{dt} = \begin{cases} \frac{m_P}{m_P C_P^L} (T_W(t) - T_P(t)) & \text{if } T_P < T_{melt}^P \\ \frac{dT_P}{dt} = \frac{m_P}{m_P C_P^L} (T_W(t) - T_P(t)) & \text{if } T_P > T_{melt}^P \\ 0 & \text{if } T_P = T_{melt}^P \text{ and } 0 < \phi < 1 \end{cases} \)<br>The temperature remains constant at \( T_{melt}^P \), even with the heating (or cooling),<br>until the phase change has occurred for all of the material; that is as<br>long as \( 0 < \phi < 1 \). \( \phi \) (from DM4) is determined as part of the heat energy<br>in the PCM, as given in IM4<br>\( t_{melt}^P \), the temperature at which melting begins.<br>\( t_{melt}^P \), the temperature at which melting ends. |
| Description | \( T_W \) is water temperature (\( ^\circ \)C).<br>\( T_P \) is the PCM temperature (\( ^\circ \)C).<br>\( \tau_P^S = \frac{m_P C_P^S}{h_P A_P} \) is a constant (s).<br>\( \tau_P^L = \frac{m_P C_P^L}{h_P A_P} \) is a constant (s). |
| Sources | [4] |
| Ref. By | IM1, IM4 |

Figure 2.11: Sample instance model.

# 2.4 Justification

Part of the justification for the document driven approach presented in
this chapter is an appeal to the value of a systematic, rigorous, engineering
approach. This approach has been successful in other domains, so it stands
to reason that it should be successful for scientific software. The example
of the solar water heating tank provides partial support for this, since the
documentation and code were positively reviewed by a mechanical engineer.
Although only providing anecdotal evidence in support of the documentation,
the reviewer liked the explicit assumptions; the careful description of
names, nomenclature and units; and, the explicit planning for change in the
design. The reviewer thought that the documentation captured knowledge
that would facilitate new project members quickly getting up to speed. The