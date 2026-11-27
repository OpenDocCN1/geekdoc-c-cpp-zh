Then the number of independent curves per row of numerical data is determined by dividing the total number of columns of “m_dOutputMatrix” by the number of time points at which signal output was generated. For example, if the matrix of output signals (“m_dOutputMatrix”)

$$F(t) = \left[\begin{array}{cccc} s_1(t_0) & s_2(t_0) & \dots & s_n(t_0) \\ s_1(t_0) & s_2(t_0) & \dots & s_n(t_0) \\ \dots & \dots & \dots & \dots \\ s_1(t_n) & s_2(t_n) & \dots & s_n(t_n) \end{array}\right]$$ (20.1)

where \(s_i(t_k)\) are the components of the signal data for \(i \in [1, S]\) and \(k \in [0, n]\), where \(S\) denotes the total number of signals (four in this example) and \(n\) denotes the final time-point index of the simulation, then the number of signals per row (for this example) is \(2(n + 1)n(n + 1) = 2\). Note that each signal submatrix is generated for each time point of the simulation.

A nested for loop is then entered to iterate over the rows of data (“for(j)”), the signals per row (“for(sig)”), and all time points for the particular signal (“for(i)”). The point on the graph to be drawn, denoted “data_pt”, has its x and y components specified according to the current time point across the horizontal time-based domain and the fraction of the signal value of the total data range scaled within the box height, in the vertical domain, respectively. Curves are drawn in a unique color using the to-be-added `SelectGraphCurveColors()` function.

Finally, a call is made to `GetTimeParameters()` to obtain the initial (\(t_0\)) and final (\(t_f\)) simulation times and the time-step size (\(\delta t\)), and then the x and y axes text labels are placed on the graph beside the vertical and horizontal grid lines, respectively, using the function `TextOut()`.

# 20.5.4 DRAWING PROBLEM DUE TO A CHANGE IN ACTIVE DOCUMENT STATUS

Note that in the `DrawGraph()` function mentioned earlier, the statement “CDiagramEngDoc *pDoc = GetDocument()” is made to get a pointer to the underlying document, i.e., a pointer-to-CD iagramEngDoc associated with the graph view. The `GetDocument()` function used is the inline definition of the function, i.e., `COutputBlockView::GetDocument()`, present in the “OutputBlockView.h” header file mentioned earlier (introduced when adding the COutputBlockView class to the project). If the global function, `GetDocumentGlobalFn()`, is used instead of the View class’ version to get the active document, then the drawing would be correct if there were only one document. However, for multiple document interface (MDI) applications, if there were more than one document, each of which containing a system model with an output block for which there were a visible graph, then upon changing the “active” state of a document/window due to mouse movement by the user from one model to another, erroneous drawing would result. Hence, only the View class, `COutputBlockView`, version of `GetDocument()` and not the global definition, `GetDocumentGlobalFn()`, of the document retrieval function can be used.

The developer may experiment with this problem by creating a message box, using the following sample code, to display the address of the document being retrieved, both in the `COutputBlockView::OnDraw()` and `OutputBlockView::DrawGraph()` functions, where the `GetDocument()` and `GetDocumentGlobalFn()` functions are used in the former and latter, respectively. The addresses of the documents change upon changing the active window: this is a shock at first, but actually understandable, since the two versions of the document retrieval function behave differently! The `GetDocument()` function gets the document associated with the view, whereas the `GetDocumentGlobalFn()` function gets the active document!

```
CString sMsg;
sMsg.Format("\n OnDraw() : pDoc = %p\n", pDoc);
AfxMessageBox(sMsg, MB_OK, 0);
CString sMsg;
sMsg.Format("\n DrawGraph() : pDoc = %p\n", pDoc);
AfxMessageBox(sMsg, MB_OK, 0);
```