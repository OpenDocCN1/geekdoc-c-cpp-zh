
**TABLE 25.6 CSignal Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
| :--- | :--- | :--- |
| int | m_iNcols | No. of columns of signal matrix |
| int | m_iNrows | No. of rows of signal matrix |
| int | m_iValidity | Signal-data-based validity |
| double** | m_dSignalMatrix | Signal matrix value |
| CString | m_strOutputSignal | Output signal as a CString |
| CString | m_strSignalName | Signal name |

## 25.2.7 Derived-Block Class Data

All the CBlock-derived classes each have particular information in addition to that held by the aforementioned classes: CBlock, CBlockShape, and CPort.

### 25.2.7.1 CConstantBlock Data

The CConstantBlock class contains the constant value recorded in a matrix, “m_dConstMatrix”, including its dimensions, “m_iNrows” and “m_iNcols”. The CString variable “m_strConstValue” is not required for serialization purposes, since it represents the equivalent matrix data and can be reinitialized after reading in the double data followed by conversion of the double data to a CString (Table 25.7).

**TABLE 25.7 CConstantBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
| :--- | :--- | :--- |
| int | m_iNcols | No. of columns of constant matrix |
| int | m_iNrows | No. of rows of constant matrix |
| double** | m_dConstMatrix | Constant matrix |
| CString | m_strConstValue | CString constant matrix |

### 25.2.7.2 CDerivativeBlock Data

The CDerivativeBlock class contains data members used in the evaluation of the numerical derivative. The only variable that needs to be serialized is the derivative method, “m_iDerivativeMethod”; the remaining variables are used dynamically (Table 25.8).

**TABLE 25.8 CDerivativeBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
|---|---|---|
| int | m_iCnt_ref | Reference time count |
| int | m_iDerivativeMethod | Derivative method: three-point, five-point |
| int | m_iNCallsPerTimeCnt | No. of times function called per time point |
| int | m_iNrows | No. of rows of incoming signal data |
| double* | m_f_at_t_times_h | f(t - h) |
| double* | m_f_at_t_minus_2h | f(t - 2h) |
| double** | m_dMatrixOut | Matrix data of output signal |

### 25.2.7.3 CDivideBlock Data

The CDivideBlock class is used to perform division and multiplication of input signals; hence, the number of divide and multiply input ports, “m_iNDivideInputs” and “m_iNMultiplyInputs”, respectively, are required and so too the multiplication type, “m_iMultType”, denoting elemental or matrix multiplication (Table 25.9).

**TABLE 25.9 CDivideBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
|---|---|---|
| int | m_iMultType | Multiplication type: elemental, matrix |
| int | m_iNDivideInputs | No. of division input ports |
| int | m_iNMultiplyInputs | No. of multiplication input ports |

### 25.2.7.4 CGainBlock Data

The CGainBlock class is used to contain the gain matrix, “m_dGainMatrix”, its dimensions, “m_iNrows” and “m_iNcols”; and the gain type, “m_iGainType”: elemental, gain-times-input, or input-times-gain. The CString variable has the same function as that in the CConstantBlock class and records the gain matrix as a string for dialog window parameter input purposes and hence does not need to be serialized (Table 25.10).

**TABLE 25.10 CGainBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
|---|---|---|
| int | m_iGainType | Gain type: elemental, gain x input, input x gain |
| int | m_iNcols | No. of columns of gain matrix |
| int | m_iNrows | No. of rows of gain matrix |
| double** | m_dGainMatrix | Gain matrix |
| CString | m_strGainValue | CString gain matrix |

### 25.2.7.5 CIntegrator Data

The CIntegratorBlock class holds member variables used to evaluate the numerical integral of an incoming signal. Most variables are used in the dynamic integral evaluation, but the initial condition vector, "m_dICVector", and its length, "m_iLength", are required for serialization purposes. The CString variable "m_strICVector" is the CString equivalent of the pointer-to-double "m_dICVector" and can be regenerated from double values and hence does not need to be saved (Table 25.11).

**TABLE 25.11 CIntegrator Serialization Data: Data Type, Member Variable, and Description**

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

### 25.2.7.6 CLinearFnBlock Data

The CLinearFnBlock class retains data values concerning the generation of a linear function f(t); with initial and final activation times, f_a0 and f_a1 respectively; an initial signal value f(t_a0); and derivative, f'(t), for t \in [t_a0, t_a1]. All member variable data need to be serialized (Table 25.12).

**TABLE 25.12 CLinearFnBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
| :--- | :--- | :--- |
| double | m_dDerivative | Derivative of linear function |
| double | m_dTimeFinal | Final time of signal activation |
| double | m_dTimeInit | Initial time of signal activation |
| double | m_dValueInit | Initial value of signal |

### 25.2.7.7 COutputBlock Data

The COutputBlock class will provide a mechanism for the user to save data directly via a dialog window button. Hence, the contained data matrix "m_dOutputMatrix" does not need to be serialized with the system model; only the block parameter options denoting notation "m_iNotation" and time point display "m_iTimePtDisplay" need to be saved (Table 25.13).

**TABLE 25.13 COutputBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
|---|---|---|
| int | m_iNcols | No. of columns of output matrix data |
| int | m_iNotation | Type of notation: standard, scientific |
| int | m_iNrows | No. of rows of output matrix data |
| int | m_iTimePtDisplay | Time point display: show, hide |
| double** | m_dOutputMatrix | Output matrix data |

### 25.2.7.8 CSignalGeneratorBlock Data

The CSignalGeneratorBlock class retains information concerning the type of generated signal function, "m_strFtnType"; its parameters, "m_dAmplitude", "m_dFrequency", and "m_dPhase"; and its units, "m_strUnits"; all values need to be serialized (Table 25.14).

**TABLE 25.14 CSignalGeneratorBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
|---|---|---|
| double | m_dAmplitude | Amplitude of generated signal |
| double | m_dFrequency | Frequency of generated signal |
| double | m_dPhase | Phase of generated signal |
| CString | m_strFtnType | Function type: random, sine, square |
| CString | m_strUnits | Units: Hz, rad/s |

### 25.2.7.9 CSubsystemBlock Data

The CSubsystemBlock class at present simply holds the names of the input and output ports as CString arguments, "m_strInputPortName" and "m_strOutputPortName", respectively: both need to be serialized (Table 25.15).

**TABLE 25.15 CSubsystemBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
|---|---|---|
| CString | m_strInputPortName | Input port name |
| CString | m_strOutputPortName | Output port name |

### 25.2.7.10 CSubsystemInBlock Data

The CSubsystemInBlock class retains the CString name of the input port, "m_strInputPortName", which needs to be serialized (Table 25.16).

**TABLE 25.16 CSubsystemInBlock Serialization Data: Data Type, Member Variable, and Description**

| Data Type | Member Variable | Description |
|---|---|---|
| CString | m_strInputPortName | Input port name |

### 25.2.7.11 CSubsystemOutBlock Data

The CSubsystemOutBlock class contains the CString name of the output port, “m_strOutputPortName”, which needs to be serialized (Table 25.17).

### 25.2.7.12 CSumBlock Data

The CSumBlock class has only two private member variables that record the number of addition and subtraction input ports, “m_iNAddInputs” and “m_iNSubtractInputs”, respectively: both integer variables need to be serialized (Table 25.18).
