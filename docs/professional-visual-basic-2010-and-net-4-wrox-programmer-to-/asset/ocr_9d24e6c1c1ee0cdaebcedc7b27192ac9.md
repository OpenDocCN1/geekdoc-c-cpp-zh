# # Catching Parallel Loop Exceptions

As many iterations run in parallel, many exceptions can occur in parallel. The classic exception management techniques used in sequential code aren't useful with parallel loops.

When the code inside the delegate that is being called in each parallelized iteration throws an exception that isn't captured inside the delegate, it becomes part of a set of exceptions, handled by the new System.AggregateException class.

You have already learned how to handle exceptions in your sequential code in Chapter 6. You can apply almost the same techniques. The only difference is when an exception is thrown inside the loop body, which is a delegate. Listing 33-10 shows a new version of the Parallel.ForEachGenerateMD5Hashes subroutine, called Parallel.ForEachGenerateMD5HashesException. Now, the body throws a TimeOutException if the elapsed time is more than three seconds:

```
If (sw.Elapsed.Seconds > 3) Then
    Throw New TimeoutException("Parallel.ForEach is taking more than 3 seconds to complete.")
End If
```

![](bbox=[0.11, 0.34, 0.16, 0.385])

# ## LISTING 33-10: A new version of the ParallelForEachGenerateMD5Hashes subroutine, throwing and handling exceptions

```
Sub Parallel.ForEachGenerateMD5HashesExceptions()
    Dim sw As Stopwatch.StartNew()
    Dim inputData = GenerateMD5InputData()
    Dim loopResult As ParallelLoopResult
    Try
        loopResult = Parallel.ForEach(inputData,
            Sub(number As Integer, loopState As ParallelLoopState)
            ' If LoopState.ShouldExitCurrentIteration Then
            '     Exit Sub
            ' End If
            Dim md5 As MD5 = MD5.Create()
            Dim result() As Byte
            Dim data() As Byte
            Dim fileName As String
            data = Encoding.Unicode.GetBytes(Environment.UserName + number.ToString())
            result = md5.ComputeHash(data)
            hexString = Convert.ToHexString(result)
            If (sw.Elapsed.Seconds > 3) Then
                Throw New TimeoutException("Parallel.ForEach is taking
more than 3 seconds to complete.")
            End If
            Console.WriteLine("MD5: " + hexString)
            End Sub
        Catch ex As AggregateException
            For Each innerRx As Exception In ex.InnerExceptions
                Debug.WriteLine(innerRx.ToString())
                ' Do something considering the innerRx Exception
            Next
        End Try
        DisplayParallelLoopResult(loopResult)
        Debug.WriteLine("MD5: " + sw.Elapsed.ToString())
    End Sub
```

A Try...Catch...End Try block encloses the call to Parallel.ForEach. Nevertheless, the line that catches the exceptions is Catch ex As AggregateException