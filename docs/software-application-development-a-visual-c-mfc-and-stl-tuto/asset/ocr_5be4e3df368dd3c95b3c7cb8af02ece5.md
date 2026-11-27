# TABLE 25.17 CSubsystemOutBlock Serialization Data: Data Type, Member Variable, and Description

| Data Type | Member Variable | Description |
|---|---|---|
| CString | m_strOutputPortName | Output port name |

# TABLE 25.18 CSumBlock Serialization Data: Data Type, Member Variable, and Description

| Data Type | Member Variable | Description |
|---|---|---|
| int | m_iNAddInputs | No. of addition inputs |
| int | m_iNSubtractInputs | No. of subtraction inputs |

# TABLE 25.19 CTransferFnBlock Serialization Data: Data Type, Member Variable, and Description

| Data Type | Member Variable | Description |
|---|---|---|
| int | m_iLengthDenom | Length of denominator coefficient vector |
| int | m_iLengthNumer | Length of numerator coefficient vector |
| double* | m_dDenomVector | Vector of denominator coefficients |
| double* | m_dNumerVector | Vector of numerator coefficients |
| CString | m_strDenomCoeffs | Denominator coefficients |
| CString | m_strNumerCoeffs | Numerator coefficients |

# 25.2.7.13 CTransferFnBlock Data

The CTransferFnBlock class contains information about the numerator and denominator coefficient vectors used in a transfer function. The vectors "m_dNumerVector" and "m_dDenomVector" and their lengths "m_iLengthNumer" and "m_iLengthDenom" need to be serialized, but the CString equivalents of the vectors used for dialog window display purposes can be regenerated from their numerical counterparts and do not need to be serialized (Table 25.19).

# 25.3 EVENT-HANDLER FUNCTIONS FOR FILE INPUT/OUTPUT

The reading and writing out of all the necessary data members of the classes listed earlier are initiated by choosing either the Open, Save, Save As, Close, or Exit options under the File menu of the DiagramEng application. The event-handler functions associated with these menu entries then create the familiar Open or Save As dialog window for opening or saving files, respectively.

# 25.3.1 Child Frame-Based Event-Handler Functions

Five key event-handler functions need to be added to the CDiagramEngDoc and CDiagramEngApp classes for the Open, Save, As, Save, Close, and Exit entries of the File menu: (1) Open opens an existing file, (2) Save As allows the user to save the document content in a user-specified file, (3) Save saves