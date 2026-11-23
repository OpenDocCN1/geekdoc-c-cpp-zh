
## LISTING 33-1: Simple serial AES keys and MD5 hash generators

```
Imports System
Imports System.Text
Imports System.Security.Cryptography
' This import will be used later to run code in parallel
Imports System.Threading.Tasks

Module Module1

    Private Const NUM_AES_KEYS As Integer = 800000
    Private Const NUM_MD5_HASHES As Integer = 100000

    Function ConvertToHexString(ByVal byteArray() As Byte)
        ' Convert the byte array to hexadecimal string
        Dim sb As New StringBuilder()
        For i As Integer = 0 To (byteArray.Length() - 1)
            sb.Append(byteArray(i).ToString("X2"))
        Next
        Return sb.ToString()
    End Function

    Sub GenerateAESKeys()
        Dim sw = Stopwatch.StartNew()
        Dim aesM As New AesManaged()
        Dim result() As Byte
        Dim i As Integer = 1
        For i As Integer = 1 To NUM_AES_KEYS
            aesM.GenerateKey()
            result = aesM.Key
            hexString = ConvertToHexString(result)
        Next
        Console.WriteLine("AES: " + sw.Elapsed.ToString())
    End Sub

    Sub GenerateMD5Hashes()
        Dim sw = Stopwatch.StartNew()
        Dim md5M As MD5 = MD5.Create()
        Dim result() As Byte
        Dim hexString As String
        Dim i As Integer = 1
        For i As Integer = 1 To NUM_MD5_HASHES
            data = Encoding.Unicode.GetBytes(Environment.UserName + i.ToString())
            result = md5M.ComputeHash(data)
            hexString = ConvertToHexString(result)
            ' Console.WriteLine(hexString)
        Next
        Debug.WriteLine("MD5: " + sw.Elapsed.ToString())
    End Sub

    Sub Main()
        Dim sw = Stopwatch.StartNew()
        GenerateAESKeys()
        GenerateMD5Hashes()
        Debug.WriteLine(sw.Elapsed.ToString())
        ' Display the results and wait for the user to press a key
        Console.ReadLine()
    End Sub
End Module
```

Code snippet from Listing 33-1

The For loop in the GenerateAESKeys subroutine doesn't use its controlled variable (i) in its code because it just controls the number of times it generates a random AES key. However, the For loop in the GenerateMD5Hashes subroutine uses its controlled variable (i) to add a number to the computer's user name. Then, it uses this string as the input data to call the method that computes its hash, as shown here:

```
For i As Integer = 1 To No_Of_HASHES
    Dim userName As String = My.Computer.Name
    result = md5Crypto.ComputeHash(System.Text.Encoding.UTF8.GetBytes(Environment.UserName + i.ToString()))
    hexString = ConvertToHexString(result)
    Console.WriteLine(hexString)
Next
```

Code snippet from Listing 33-1

The lines of code that write the generated keys and hashes to the default console output appear commented in Listing 33-1 because these operations would generate a bottleneck that would distort the accuracy of the time measurement.

Figure 33-3 shows the sequential execution flow for this application and the time it takes to run each of the two aforementioned subroutines in a specific computer with a dual-core microprocessor.

![](img/855329d412afe94041d9d66af91073f1_1102_0.png)

## FIGURE 33-3

GenerateAESKeys and GenerateMD5Hashes need approximately 14 seconds to run. The first one takes 8 seconds and the latter 6 seconds. Of course, these times will vary considerably according to the underlying hardware configuration.

There is no interaction between these two subroutines. Thus, they are completely independent from each other. As the subroutines run one after the other, in a sequential way, they aren't taking advantage of the parallel processing capabilities offered by the additional core(s). Therefore, these two subroutines represent a clear hotspot where parallelism could help to achieve a significant speedup over sequential execution. For example, it is possible to run both subroutines in parallel using Parallel.Invoke.

## Measuring Speedups Achieved by Parallel Execution

Replace the Main subroutine shown in the simple console application with the following new version, launching both GenerateAESKeys and GenerateMD5Hashes in parallel, using Parallel.Invoke:

```
Sub Main()
    Dim sw = Stopwatch.StartNew()
    Parallel.Invoke(Sub() GenerateAESKeys(), Sub() GenerateMD5Hashes())
    Console.WriteLine(sw.Elapsed.ToString())
End Sub
```

Figure 33-4 shows the parallel execution flow for the new version of this application and the time it takes to run each of the two subroutines in a specific computer with a dual-core microprocessor.

![](img/855329d412afe94041d9d66af91073f1_1103_0.png)

## FIGURE 33-4

Now, GenerateAESKeys and GenerateMD5Hashes need approximately nine seconds to run because they take advantage of both cores offered by the microprocessor. Thus, it is possible to calculate the speedup achieved using the following formula:

Speedup = (Serial execution time) / (Parallel execution time)

In the preceding example, 14 / 9 = 1.56 times faster, usually expressed as a 1.56x speedup over the sequential version. GenerateAESKeys takes more time than GenerateMD5Hashes to run, nine seconds versus six seconds. However, Parallel.Invoke doesn’t continue with the next line until all the delegates finish their execution. Therefore, during the three seconds, the application is not taking advantage of one of the cores, as shown in Figure 33-5.

![](img/855329d412afe94041d9d66af91073f1_1103_1.png)

## FIGURE 33-5

In addition, if this application runs on a computer with a quad-core microprocessor, its speedup over the sequential version would be nearly the same, as it won’t scale to take advantage of the two additional cores found in the underlying hardware.

In this section, you saw how it is possible to detect hotspots by adding some code to measure the elapsed time to run certain methods. By changing just a few lines of code, a noticeable improvement in speed was achieved. Now it is time to learn other TPL structures that can help to achieve better results and offer improved scalability when the number of available cores increases.

> There is no need to initialize TPL in order to begin working with its classes and methods. TPL does a lot of work under the hood and does its best to optimize its scheduling mechanisms to take advantage of the underlying hardware at runtime. However, choosing the right structure to parallelize a hotspot is a very important task.

## Understanding Parallel and Concurrent Execution

Now, uncomment the lines that send output to the console in both GenerateAESKeys and GenerateMD5Hashes:

```
Console.WriteLine(hexString)
```

Writing to the console will generate a bottleneck for the parallel execution. However, this time, there is no need to measure accurate times. Instead, you can view the output to determine that both methods are running in parallel. Listing 33-2 shows a sample console output generated by this application. The highlighted lines, the shorter hexadecimal strings, correspond to the MD5 hashes. The others represent AES keys. Each AES key takes less time to generate than each MD5 hash. Remember that the code creates 800,000 AES keys (NUM_AES_KEYS) and 100,000 MD5 hashes (NUM_MD5_HASHES).

## LISTING 33-2: Example output generated by AES keys and MD5 hash generators running in parallel

```
0364DBC9AF3AE3AC7F93C53AAE6D019348087634C3033C47D096C72F89D7254
E410CB82299D2C9F802B097B2C1F89
66G7B5RA8CF774AG7CCCDDFE3D746B7D2D141C82C7579016B62E0D731F87113D
66G7B5RA8CF774AG7CCCDDFE3D746B7D2D141C82C7579016B62E0D731F87113D
66G7B5RA8CF774AG7CCCDDFE3D746B7D2D141C82C7579016B62E0D731F87113D
C4EF1D0FF459AC6591B323652D646C79651524A784B8154D7BAD4AC41B47D1B3
AF521D64F9C5AC69517B326552D646C79651524A784B8154D7BAD4AC41B47D1B3
AF521D64F9C5AC69517B326552D646C79651524A784B8154D7BAD4AC41B47D1B3
AF521D64F9C5AC69517B326552D646C79651524A784B8154D7BAD4AC41B47D1B3
D7655470D4DDC949C2F1327D07BA43
0B4F124027F0D225D6995D697D74A3
8515C9AA0137B7D4C093713859593022
1415C197F93306D3518672127F6B80D5542547B89AF29D22E37B3C4B9F9E6B49
20B733D3646484895055D006D0F1027E1B38C46489F7722E809D5457907
A0D86E6B0D444D749F02C9E97E8835F5F8BDE207C415C5CC424D990C9D26
0686C921454397A266514BD989F29F5FBD0D001HH15D49101HD3DE3178757701
9D8ABF0077C9091B17AC7679F7175A
F3EFB20A496D990FA8FAC17B84E268
B3A42A25300375487528C5C7D4156C300D3C6A1A759A0010E189E5045CB85
94D0760E8D07044440D47E894792544C90D0D79D072234A52EBBA314C8649
70E56111213655D5F4D6F656238CASDLE
196D194A2B768AD0186652645C67C5
BA7C98A7B2646598D983365C25D045DC
875DA551A2C385F8B050D19AD1AE27D6C7FB2F8FC93EB4A34C5D47C2467F27E
C1A2C86868C031F1E03C096BEB11B807C64A55D10460FA0F1C17BC7ADAE267
46E1F426604C79FF725296006A13D93F2B27AD4BAF3764F887FFD09D8B78
```
