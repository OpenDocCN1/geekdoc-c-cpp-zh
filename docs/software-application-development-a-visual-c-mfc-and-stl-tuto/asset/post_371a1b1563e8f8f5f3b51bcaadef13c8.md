
Now add the MatrixMultiply() function to the “DiagramEngDoc.cpp” source file, beneath the matrix and vector printing functions, and edit the code as shown in the following.

```cpp
void MatrixMultiply(int nrowsA, int ncolsA, int ncolsB, double **A,
                    double **B, double **C)
{
    int i;
    int j;
    int k;

    // Matrix multiplication
    // A: nrowsA x ncolsA
    // B: nrowsB x ncolsB
    // C: nrowsA x ncolsB
    // C = A*B

    // Nullify C
    for(i=0; i<nrowsA; i++)
    {
        for(j=0; j<ncolsB; j++)
        {
            C[i][j] = 0.0;
        }
    }

    // Matrix multiplication
    for(k=0; k<ncolsB; k++)
    {
        for(i=0; i<nrowsA; i++)
        {
            for(j=0; j<ncolsA; j++)
            {
                C[i][k] = C[i][k] + A[i][j]*B[j][k];
                //printf(" C[%d][%d] = %f\n, i, k, C[i][k]);
            }
        }
    }

    return;
}
```

The MatrixMultiply() function simply multiplies input matrices A and B to generate the result C = AB. A simple entry model involving a Constant, Gain, and Output block is shown in Figure 21.5; the user may enter a constant value C = [1 2; 3 4] and a gain value k = [1, 2]' and choose the Input "Gain" gain type, to test that the output y = Ck = [5, 11]'.

## 21.5 SUM BLOCK DATA OPERATION

The Sum block as shown in Figure 21.7 is a mathematical operations block that adds or subtracts a minimum of two input signals and generates a single output signal. The user specifies the number of addition and subtraction inputs as shown in the parameter input dialog window (Figure 21.8) and may change the default port settings using the Port Properties dialog window if desired. The summation operation may be performed using scalar (c), vector (c), and matrix (C) data, provided the dimensions ("nrows" and "ncols") of the component signals being summed are the same.

![](img/6111abe16905abce988c6281cdf49178_584_0.png)

FIGURE 21.7 Scalar summation operation involving a Signal Generator block and a Constant block.

![](img/6111abe16905abce988c6281cdf49178_584_1.png)

FIGURE 21.8 Sum block parameter input dialog window specifying the number of addition and subtraction inputs.

Add a public virtual member function to the CSumBlock class with the prototype: virtual int CSumBlock::OperateOnData(int t_cnt, double t, double delta_t). Edit the function as shown in the following to perform the addition and subtraction operations writing the result to the output connection's CSignal data member.

```cpp
int CSumBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
    int i;
    int j;
    int first_in = 1;        // first input data flag
    int nrows = 0;           // no. of rows of data
    int nrows_del;           // no. of rows to delete of matrix_out
    int ncols = 0;           // no. of cols of data
    int nrows_ref = 0;       // ref. no. of rows of data
    int ncols_ref = 0;       // ref. no. of cols of data
    int valid = 0;           // (-1) operational error,
                             // (0) read/write error, (1) no error
    double **matrix_in = NULL;   // input signal
    double **matrix_out = NULL;  // output signal

    CString port_name; // port name for sum block: "m_" or "s_"
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.
    list<CConnection*>::iterator it_con; // iterator for list of CConnection ptrs.
    vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs.
    vector<CPort*> *vec_of_input_ports = GetVectorOfInputPorts();

    // Get connection list
    list<CConnection*> &con_list = GetParentSystemModel()->GetConnectionList();

    // -- ITERATE OVER ALL PORTS AND CHECK INPUT SIGNAL DATA DIMENSIONALITY
    for(it_port = vec_of_input_ports.begin(); it_port != vec_of_input_ports.end(); it_port++)
    {
        for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
        {
            if((*it_con)->GetRefToPort() == *it_port) // if the input port of this connection is the current port
            {
                valid = (*it_con)->GetSignal()->GetSignalValidity();
                if(valid == 0)
                {
                    return valid; // invalid signal hence return
                }
                else if(valid == 1)
                {
                    (*it_con)->GetSignal()->GetSignalDataDimensions(&nrows, &ncols);
                    if(first_in)
                    {
                        nrows_ref = nrows;
                        ncols_ref = ncols;
                        first_in = 0;
                    }
                    else
                    {
                        if((nrows != nrows_ref) || (ncols != ncols_ref))
                        {
                            valid = -1; // data dimensional inconsistency

                            // Error msg concerning invalid signal or inconsistent data dimensions
                            sMsgTemp.Format("\nCSumBlock::OperateOnData()\n");
                            sMsg = sMsgTemp;
                            sMsgTemp.Format("\n Error! Inconsistent data dimensions: aborting operation. \n");
                            sMsg += sMsgTemp;
                            AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
                            return valid;
                        }
                    }
                }
            }
        }
    }

    // -- MEMORY NEW
    matrix_out = new double *[nrows]; // allocate an array of pointers-to-double
    for(i=0; i<nrows; i++)
    {
        matrix_out[i] = new double[ncols]; // allocate an array of doubles
    }
    nrows_del = nrows;

    // -- NULLIFY OUTPUT MATRIX
    for(i=0; i<nrows; i++)
    {
        for(j=0; j<ncols; j++)
        {
            matrix_out[i][j] = 0.0;
        }
    }

    // -- ITERATE OVER ALL PORTS AND PERFORM SUM OPERATION ON SIGNAL DATA
    for(it_port = vec_of_input_ports.begin(); it_port != vec_of_input_ports.end(); it_port++)
    {
        for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
        {
            if((*it_con)->GetRefToPort() == *it_port) // if the input port of this connection is the current port
            {
                matrix_in = (*it_con)->GetSignal()->GetSignalData(&nrows, &ncols);
                port_name = (*it_port)->GetPortName();
            }

            // MATRIX OPERATION
            if(port_name == "*+")
            {
                for(i=0; i<nrows; i++)
                {
                    for(j=0; j<ncols; j++)
                    {
                        matrix_out[i][j] = matrix_out[i][j] + matrix_in[i][j];
                    }
                }
            }
            else if(port_name == "-")
            {
                for(i=0; i<nrows; i++)
                {
                    for(j=0; j<ncols; j++)
                    {
                        matrix_out[i][j] = matrix_out[i][j] - matrix_in[i][j];
                    }
                }
            }
        }
    }

    // WRITE DATA TO OUTPUT SIGNAL
    valid = WriteDataToOutputSignal(matrix_out, nrows, ncols);
    // Error msg.
    if(valid == -1)
    {
        sMsgTemp.Format("\n CSumBlock::OperateOnData() \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n Error in data dimensionality. \n");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
    }

    // -- MEMORY DELETE
    for(i=0; i<nrows_del; i++)
    {
        delete [] matrix_out[i]; // delete the row arrays
    }
    delete [] matrix_out; // delete the array (column vector) holding the row arrays

    return valid;
}
```

The OperateOnData() function of the CSumBlock is divided into two main sections. The first iterates over all the Sum block ports and determines whether the signal data dimensions of the connections attached to the ports are consistent through a call to GetSignalDataDimensions(); if the dimensions are inconsistent, an error message is printed and the function returns valid = -1; and if the dimensions are consistent, then control flow progresses to the Sum operation section.

The Sum block iterates over all its ports, determines whether a connection is attached to the current port, and obtains the CSignal data and type of operation through the calls to GetSignalData() and GetSignalName(), respectively. Then a running sum is made by updating the output matrix with the new data, where the port sign, "port_name", indicates either the addition or subtraction operation. Finally, the output data are written to the output signal through a call to WriteDataToOutputSignal().

The developer will have noticed that the signal dimensions are obtained through a call to GetSignalDataDimensions(). Hence, add a public member function to the CSignal class with the prototype: void CSignal::GetSignalDataDimensions(int *nrows, int *ncols). Edit the function as shown in the following to simply write the value of the CSignal class member variables, "m_iNrows" and "m_iNcols", into the incoming arguments, "nrows" and "ncols", respectively.

```cpp
void CSignal::GetSignalDataDimensions(int *nrows, int *ncols)
{
    // Addresses of nrows and ncols are passed, hence deref. with a ptr.
    // Assign CSignal data values
    *nrows = m_iNrows;
    *ncols = m_iNcols;
    return;
}
```

## 21.6 DERIVATIVE BLOCK DATA OPERATION

The Derivative block's OperateOnData() function performs either a three-point or a five-point derivative calculation f'(t) given the input signal f(t) at the current time point t and any required previous values f(t - h) or f(t - 2h), where h = \Delta t is the time-step size of the simulation.

### 21.6.1 THREE-POINT DERIVATIVE

The three-point derivative of a function, as presented in Ref. [1], is

f'(t) \approx \frac{f(t+h) - f(t-h)}{2h} (21.1)

However, to evaluate the derivative f'(t) at the current time point t, the value of the function f(t + h) at the next time point t + h is required; this would not be available during the time-based simulation without performing an extrapolation, forward in time, of the function f(t) being differentiated. Hence, to transform the expression of the derivative to one that involves known function values, a linear extrapolation is required. To perform a linear extrapolation, the two-point form of the equation of a line,

f(t^*) = f_0 + \frac{\dot{f} - f_0}{t_1 - t_0} (t^* - t_0) (21.2)

may be used, where t^* is the time to be extrapolated and f_i = f(t_i) are values of the function at time points t_i for i = 0, 1 (in this case). If t^* is chosen to be t_1 + h and t_1 = t_0 + h, hence t_0 = t_1 - h, and these quantities substituted into (21.2), then

f(t_1 + h) = 2f_1 - f_0
= 2f(t_1) - f(t_1 - h) (21.3)

Now, from the definition of the three-point derivative (21.1), using t = t_1, one obtains

f'(t_1) \approx \frac{(f(t+h) - f(t_1-h))}{2h} (21.4)

and substituting in expression (21.3) results in

f'(t_1) = (2f(t_1) - f(t_1-h) - f(t_1-h)) \frac{1}{2h}
= \frac{f(t_1) - f(t_0)}{h} (21.5)
