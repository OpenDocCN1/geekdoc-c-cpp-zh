For the final example, then, you can take the original transactional component and add in a queued element, so that not only does the transfer of money take place, but that fact is also logged to a remote file. Use exactly the same queued component as last time.

Begin by making a clone of TestTransactions called TestQueuedTransactions. Add a reference to Queues and an Imports statement:

```
Imports System.Runtime.InteropServices
```

You also need a new private subroutine:

```
Private Shared Sub LogTransaction(ByVal amount As Decimal, _
    ByVal sourceBank As String, ByVal sourceAccount As String, _
    ByVal destinationBank As String, ByVal destinationAccount As String)
    Dim logger As Iqueues.Reporter
    Try
        logger = Queues.Marshal.BindToMoniker("queue://new:Queues.Reporter"),
        Queues.IReporter)
        logger.Log(String.Format("{0:c} transferred from {1}:{2} to {3}:{4}", _
            amount, sourceBank, sourceAccount, _
            destinationBank, destinationAccount))
        Marshal.ReleaseComObject(logger)
        MessageBox.Show("Message sent")
    Catch ex As Exception
        MessageBox.Show(ex.Message, "Error sending message")
    End Try
End Sub
```

This may look similar to the previous queued component example application. Finally, add a call to this subroutine in the Button_Click event handler:

```
Private Sub TransferButton_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles TransferButton.Click
    Dim txn As New Transactions.BankTransactions
    Try
        txn.TransferMoney(Cdec(Me.TransferField.Text), _
            "BankOfNrox", "Professional VB",
            "BankOfMe", "Me")
        LogTransaction(Cdec(Me.TransferField.Text), _
            "BankOfNrox", "Professional VB",
            "BankOfMe", "Me")
        MessageBox.Show(String.Format("{0:c} transferred from {1} to {2}", _
            Cdec(Me.TransferField.Text), "BankOfNrox", "BankOfMe"), _
            "Transfer Succeeded",
            MessageBoxButtons.OK,
            MessageBoxIcon.Information)
    Catch ex As Exception
        MessageBox.Show(ex.Message, "Transfer failed",
            MessageBoxButtons.OK,
            MessageBoxIcon.Error)
    End Try
End Sub
```

Here, you've included a queued component in the transaction. It's been deliberately placed at the beginning to determine whether it genuinely takes part in the two-phase committal. If the transaction fails, then you shouldn't see any messages come through the queue.