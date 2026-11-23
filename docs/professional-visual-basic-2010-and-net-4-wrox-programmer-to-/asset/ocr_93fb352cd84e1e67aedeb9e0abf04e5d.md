responsive application and the remaining core can help you run another part of code in parallel. In these cases, you want to specify the maximum degree of parallelism for a parallel loop.

# ParallelOptions

TPL enables you to specify a different maximum desired degree of parallelism by creating an instance of the new ParallelOptions class and changing the value of its MaxDegreeOfParallelism property. Listing 33-12 shows a new version of the two well-known subroutines that use Parallel.For, Parallel.GenerateAESKeysMaxDegree and Parallel.GenerateMD5HashesMaxDegree.

Now, they receive an Integer with the maximum desired degree of parallelism, maxDegree. Each subroutine creates a local instance of ParallelOptions and assigns the value received as a parameter to its MaxDegreeOfParallelism property, which is a new parameter for each parallel loop before the body. This way, the loop won’t be optimized to take advantage of all the available cores (therefore, you will not be able to take full advantage of all the real number of available cores were equal to the maximum degree of parallelism specified in the property.

```
```vb
Dim ParallelOptions As New ParallelOptions()
ParallelOptions.MaxDegreeOfParallelism = maxDegree
```
```

# LISTING 33-12: Specifying maximum desired degree of parallelism for Parallel.For loops

![](bbox=[0.1, 0.39, 0.15, 0.43])

```
```vb
Sub ParallelGenerateAESKeysMaxDegree(ByVal maxDegree As Integer)
    Dim parallelOptions As New ParallelOptions()
    parallelOptions.MaxDegreeOfParallelism = maxDegree
    Dim sw = Stopwatch.StartNew()
    Parallel.For(1, NUM_AES_KEYS + 1, parallelOptions,
        Sub(i As Integer)
            Dim result() As Byte
            Dim hexString As String
            Dim aesm As New AesManaged()
            aesm.GenerateKey()
            result = aesm.Key
            hexString = Convert.ToHexString(result)
            Console.WriteLine("AES: " + hexString)
        End Sub)
    Debug.WriteLine("AES: " + sw.Elapsed.ToString())
End Sub

Sub ParallelGenerateMD5HashesMaxDegree(ByVal maxDegree As Integer)
    Dim parallelOptions As New ParallelOptions()
    parallelOptions.MaxDegreeOfParallelism = maxDegree
    Dim sw = Stopwatch.StartNew()
    Parallel.For(1, NUM_MD5_HASHES + 1, parallelOptions,
        Sub(i As Integer)
            Dim md5 As MD5 = MD5.Create()
            Dim result() As Byte
            Dim data() As Byte
            Dim hexString As String
            data = Encoding.Unicode.GetBytes(Environment.UserName + i.ToString())
            result = md5.ComputeHash(data)
            hexString = Convert.ToHexString(result)
            Console.WriteLine("MD5: " + hexString)
        End Sub)
    Debug.WriteLine("MD5: " + sw.Elapsed.ToString())
End Sub
```
```