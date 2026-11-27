```
{
    matrix_data = (*it_con)->GetSignal() -
    >GetSignalData(&nrows, &ncols); // get signal data
    from output connection
    break;
    }
    }
    // Transfer the output matrix signal data of block 1 to the output
    // signal of block 2.
    valid = ptr_blk2->WriteDataToOutputSignal(matrix_data, nrows, ncols);
    return valid;
}
```

Two pointers-to-Block, “ptr_blk1” and “ptr_blk2”, are passed into the aforementioned function, where the output-connection-based CSignal data of the first block, referred to by “ptr_blk1”, are transferred to the output-connection object of the second block, referred to by “ptr_blk2”. The iteration over the list of block ports and the model’s list of connections is required to determine the output-connection object of the first block from which the output signal data may be retrieved. Therefore, the output signal data are written directly to the output-connection-based CSignal data of the second block.

Usually, the two blocks referred to by “ptr_blk1” and “ptr_blk2” would be found in sequence, where the first is a non-Sum block and the second a Sum block, all of whose input signals may not be known, hence not allowing the OperateOnData() function to work properly. Hence, an initial “dummy” output signal can be copied across directly and forms the initial guess, $x_{i,k|s|0}$ for the rth block, where $i \in [0, s - 1]$.

# 22.6 ADDING FUNCTIONALITY TO SET THE INITIAL OUTPUT SIGNAL

The previous section described how a preliminary signal propagation method may be used to automatically assign signal values to blocks of a model that involve a feedback loop, in particular, models that involve Sum blocks rather than Divide blocks. This is required, since an initial guess needs to be made of the signals $x_{i,k|s|0}$ for the rth block, for $i \in [0, s - 1]$, where s is the number of blocks with output signals, which form the complete signal vector $x_i = [x_{i,k|s|1}, ..., x_{i,k|s|f}]^T$ at the ith iteration, to start ($k = 0$) the iterative Newton method (22.13) to compute a system of the form (22.17).

However, if a Divide block forms the loop-repeated node in the Source-to-loop-repeated-block tour, then the dimensions of the Divide block’s output signal is required in order to propagate the signal and must be entered by the user explicitly. In addition, if the user desires to provide an initial guess for any block-output signal $x_{i,k|s|0}$ for $i \in [0, s - 1]$, then an interactive mechanism in the form of a Context menu linking up to a dialog window to allow user input is required.

# 22.6.1 ADDING A DIALOG WINDOW TO ALLOW USER INPUT

A dialog window with a simple edit box to enter numerical data, similar to that used for the Constant block, is to be added to allow the user to set initial output-connection-based CSignal data. The key steps to add a dialog window for user input to the project are as listed, while specific details are provided in the sections that follow.

+   1. Insert a dialog window and add controls.
+   2. Attach a class to the dialog window.
+   3. Attach variables to the dialog window controls.
+   4. Add functionality to the dialog window buttons.
+   5. Add functionality to initialize the dialog window variables.