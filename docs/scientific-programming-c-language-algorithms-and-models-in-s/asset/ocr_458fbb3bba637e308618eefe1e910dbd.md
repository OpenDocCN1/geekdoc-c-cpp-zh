defining a second critical exponent, \(\nu\). Near the critical point, many critical exponents, all linked to the singular parts of the observable quantities, can be defined\(^7\). The singular part of the magnetization defines the exponent \(\beta\) through the equation

\(\langle m \rangle_T \propto (T_c - T)^\beta , \quad \text{with } T < T_c \text{ and } \frac{T_c - T}{T_c} \ll 1 .\)

For the two-dimensional Ising model, we can easily derive from the exact expression of the magnetization, given in equation (19.23), the value of the critical exponent, \(\beta = 1/8\). Finally, we introduce a quantity which can also be observed experimentally, namely the magnetic susceptibility. The magnetic susceptibility is defined as the variation of the average magnetization when a very small external magnetic field is applied to the system\(^8\),

\(\chi \equiv \frac{\partial \langle m \rangle_T}{\partial H} = \frac{L^d}{T} \left( \left( m^2 \right)_T - \left( m \right)_T^2 \right) , \tag{20.15}\)

where \(L^d = N\) is the number of system variables. The divergence of the susceptibility at the critical point defines a critical exponent \(\gamma\) through the formula

\(\chi \propto |T - T_c|^{-\gamma} , \quad \text{with } \frac{|T - T_c|}{T_c} \ll 1 .\)

The last condition reminds us the fact that the divergence of the singular parts are well-defined only strictly near to the critical point.

Even though it is possible to define many different critical exponents, not all of these are independent. Indeed, there are relations between them which should be respected. For example, in the case of a second order phase transition at finite temperature (such as the one of the Ising model) it can be proved that only two critical exponents are actually independent. We show how to obtain one of the *scaling relations* constraining the values of the critical exponents. In expression (20.15) we substitute the magnetization with its definition, \(m = L^{-d} \sum_i s_i\), and obtain

\(\chi = \frac{1}{TL^d} \sum_{i,j} \left( \langle s_i s_j \rangle_T - \langle s_i \rangle_T \langle s_j \rangle_T \right) = \frac{1}{T} \int G(|\vec{r}|, T) d^d r \propto \propto \int_0^\infty \frac{\tilde{G}(r|\xi)}{r^{d-2+\eta}} r^{d-1} dr = \xi^{2-\eta} \propto \int_0^\infty \frac{\tilde{G}(x)}{x^{d-2+\eta}} dx \propto \xi^{2-\eta} , \tag{20.16}\)

\(^7\)Given a generic function of the temperature, we can always decompose it in a regular and a singular part, \(f(T) = f_{reg}(T) + f_{sing}(T)\). For \(T \to T_c\), the first one is limited, as all its derivatives, while the singular part has some diverging derivative. \(^8\)We prefer to define the susceptibility as an intensive quantity, i.e. not growing with the system size, although in the majority of textbooks it is defined as an extensive quantity \(\chi = \partial \langle M \rangle_T / \partial H\).