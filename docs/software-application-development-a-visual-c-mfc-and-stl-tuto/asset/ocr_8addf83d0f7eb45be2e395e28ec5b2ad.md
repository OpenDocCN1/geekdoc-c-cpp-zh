\(\dot{y}_{t-h}\) is updated with the incoming signal \(\dot{y}_t\) of the current iteration (\(t\)), i.e., \(\dot{y}_{t-h} \leftarrow \dot{y}_t\), and \(y_{t-h}\) is updated with the current output signal \(y_t\), i.e., \(y_{t-h} \leftarrow y_t\), in preparation for the next call to the function, whereupon the previously recorded \(y_{t-h}\) and \(\dot{y}_{t-h}\) values will be used to generate the next output signal, i.e., \(y_t = y_{t-h} + h\dot{y}_{t-h}\) as shown in Figure 21.13b for \(t_1\) and in general for \(t\) in Figure 21.13c.

That is, the signal \(y_t\) generated at time \(t\) makes use of the signals \(y_{t-h}\) and \(\dot{y}_{t-h}\), i.e., the stored signal output and incoming input signal at the previous time-step, respectively. Hence, the current output \(y_t\) is not dependent on the current input \(\dot{y}_t\), but \(\dot{y}_t\) is required for storage purposes at the current time-step to be used at the next time-step.

Finally, the output signal, “m_dMatrixOut”, is assigned \(y\), and written to the CConnection object’s CSignal data member, and local memory is deleted.

# 21.7.5.2 Addition of the EulerMethod() Function

The OperateOnData() function makes use of the first-order Euler integration method as shown earlier. Add a public member function to the CIntegratorBlock class with the prototype: int CIntegratorBlock::EulerMethod(double \*y_at_t, double \*m_y_at_t_minus_h, double \*m_y_dot_at_t_minus_h, double delta_t, int length_y). Edit the code as shown in the following to perform one step of Euler’s method (21.34).

```
int CIntegratorBlock::EulerMethod(double *y_at_t, double *m_y_at_t_minus_h,
                                      double *m_y_dot_at_t_minus_h, double delta_t, int length_y)
{
    int i;

    // Euler's Method: y_i = y_i-1 + h*y_dot_i-1
    // for(i=0; i<length_y; i++)
    {
        y_at_t[i] = m_y_at_t_minus_h[i] + delta_t*m_y_dot_at_t_minus_h[i];
    }

    return 0;
}
```

Euler's method determines the state value \(y\), given the state value and its derivative at the previous time-step, \(y_{t-h}\) and \(\dot{y}_{t-h} (= f(t - h, y_{t-h}))\), respectively, and the time-step size \(h = \Delta t\), i.e.,

\(y_t = y_{t-h} + h\dot{y}_{t-h}\) (21.35)

for \(t \in [0, N]\). Only one step is being made and only \(y\) is being evaluated.

At this stage, only Euler's method has been provided; methods of higher order, e.g., the fourth-order Runge-Kutta method, will be written and added to the project in future.

# 21.7.5.3 Addition of the GetIntegrationMethod() Function

The developer will have noticed the call to GetIntegrationMethod() made upon the CSystemModel object, “m_SystemModel”, in the CIntegratorBlock::OperateOnData() function mentioned earlier. Hence, add a public constant member method to the CSystemModel class with the prototype: CString CSystemModel::GetIntegrationMethod(void) const.