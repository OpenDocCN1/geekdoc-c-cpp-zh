| Data Type | Member Variable | Description |
| :--- | :--- | :--- |
| int | m_iCnt_ref | Reference time count |
| int | m_iLength | Length of initial condition vector |
| int | m_iNCallsPerTimeCnt | No. of times function called per time point |
| int | m_iNcols | No. of columns of the initial condition vector |
| int | m_iNrows | No. of rows of the initial condition vector |
| int | m_iNrowsOut | No. of rows of output matrix data |
| double* | m_dCVector | Initial condition vector |
| double* | m_y_at_t_minus_h | y(t - h) |
| double* | m_y_dot_at_t_minus_h | y'(t - h) |
| double** | m_dMatrixOut | Matrix data of output signals |
| CString | m_strCVector | CString initial condition vector |

| Data Type | Member Variable | Description |
| :--- | :--- | :--- |
| double | m_dDerivative | Derivative of linear function |
| double | m_dTimeFinal | Final time of signal activation |
| double | m_dTimeInit | Initial time of signal activation |
| double | m_dValueInit | Initial value of signal |

# 25.2.7.7 COutputBlock Data

The COutputBlock class will provide a mechanism for the user to save data directly via a dialog window button. Hence, the contained data matrix "m_dOutputMatrix" does not need to be serialized with the system model; only the block parameter options denoting notation "m_iNotation" and time point display "m_iTimePtDisplay" need to be saved (Table 25.13).

# 25.2.7.8 CSignalGeneratorBlock Data

The CSignalGeneratorBlock class retains information concerning the type of generated signal function, "m_strFtnType"; its parameters, "m_dAmplitude", "m_dFrequency", and "m_dPhase"; and its units, "m_strUnits"; all values need to be serialized (Table 25.14).

# 25.2.7.9 CSubsystemBlock Data

The CSubsystemBlock class at present simply holds the names of the input and output ports as CString arguments, "m_strInputPortName" and "m_strOutputPortName", respectively: both need to be serialized (Table 25.15).

# 25.2.7.10 CSubsystemInBlock Data

The CSubsystemInBlock class retains the CString name of the input port, "m_strInputPortName", which needs to be serialized (Table 25.16).