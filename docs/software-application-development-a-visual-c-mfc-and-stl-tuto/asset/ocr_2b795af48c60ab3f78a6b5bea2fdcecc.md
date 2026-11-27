```
void CSystemModel::DeleteSourceOutputLoopLists()
{
    list <int *>::iterator it_int;

    // Delete contents of m_lstSourceOutputTour
    for(it_int = m_lstSourceOutputTour.begin(); it_int != m_lstSourceOutputTour.end(); it_int++
    {
        delete [] *it_int;
    }
    m_lstSourceOutputTour.clear();

    // Delete contents of m_lstSourceLoopTour
    for(it_int = m_lstSourceLoopTour.begin(); it_int != m_lstSourceLoopTour.end(); it_int++
    {
        delete [] *it_int;
    }
    m_lstSourceLoopTour.clear();

    return;
}
```

3. Make a call to this function from within the ValidateModel() function, prior to the call to DetermineModelFeedbackLoops(), and in the CSystemModel() destructor, as shown in bold in the following.

```
int CSystemModel::ValidateModel()
{
    int i;

    ...

    // -- INFORM USER OF END OF BUILD MODEL STAGE
    if((error1 == 1) ||| (error2 == 1) ||| (error3 == 1))
    }

    ...

    else
    {
        sMsgTemp.Format("\nCSystemModel::ValidateModel() \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n No build errors. \n");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDhelp);
    }

    // Delete any saved source-to-output or source-to-loop tour lists
    DeleteSourceOutputLoopLists();

    // Determine if the model has feedback loops, i.e. source-to-loop tours
    m_iNSourceLoopTours = 0;
    m_iInSourceLoopTours = 0;
    DetermineModelFeedbackLoops();

    if(m_iNSourceLoopTours > 0)
    {
        sMsg.Format("\nNote! The number of source-to-loop tours in the model is: %d.\n", m_iNSourceLoopTours);
```