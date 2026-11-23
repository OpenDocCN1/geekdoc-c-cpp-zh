```
' Console.WriteLine(hexString)
End Sub
Debug.WriteLine("AES: " + sw.Elapsed.ToString())
End Sub
```

# LISTING 33-4: The original GenerateMD5Hashes subroutine with the sequential For loop, and its parallelized version

# Original sequential For version

```
Sub GenerateMD5Hashes()
    Dim sw As Stopwatch = Stopwatch.StartNew()
    Dim md5 As MD5 = MD5.Create()
    Dim result() As Byte
    Dim data() As Byte
    Dim hexString As String
    For i As Integer = 1 To NUM_MD5_HASHES
        Dim dataToEncode As String = Encoding.Unicode.GetBytes(Environment.UserName + i.ToString())
        result = md5.ComputeHash(data)
        hexString = Convert.ToHexString(result)
        Console.WriteLine(hexString)
    Next
    Debug.WriteLine("MD5: " + sw.Elapsed.ToString())
End Sub
```

# Parallelized version using Parallel.For

```
Sub ParallelGenerateMD5Hashes()
    Dim sw = Stopwatch.StartNew()
    Parallel.For(1, NUM_MD5_HASHES + 1, Sub(i As Integer)
        Dim md5S As MD5 = MD5.Create()
        Dim result() As Byte
        Dim data() As Byte
        Dim hexString As String
        data = Encoding.Unicode.GetBytes(Environment.UserName + i.ToString())
        result = md5S.ComputeHash(data)
        hexString = Convert.ToHexString(result)
        Console.WriteLine(hexString)
    End Sub)
    Debug.WriteLine("MD5: " + sw.Elapsed.ToString())
End Sub
```

The most basic version of the class function Parallel.For has the following parameters:

+   fromInclusive — The first number for the iteration range (Integer or Long).

+   toExclusive — The number before which the iteration will stop, this number is an exclusive upper bound (Integer or Long). The iteration range will be from fromInclusive up to toExclusive - 1. It is very important to pay attention to this parameter because the classic For loop defines the iteration range using an inclusive upper bound. Thus, when converting a For loop to a Parallel.For loop, the classic upper bound has to be converted to an upper bound minus 1.

+   body — The delegate to be invoked, once per iteration, and without a predefined execution plan. It can be of the type Action(Of Integer) or Action(Of Long) depending on the type used in the iteration range definition.