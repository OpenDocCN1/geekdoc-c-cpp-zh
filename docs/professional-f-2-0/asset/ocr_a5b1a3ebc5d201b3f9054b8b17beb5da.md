```
```fsharp
open System
open System.Threading

type UnsafeAccessClass() =
    let mutable i = 0
    member this.IncrementTen() =
        i <- i + 10
        this

    member this.GetResult() = i
```
```

```
```fsharp
let asyncExecuteClass (ac: UnsafeAccessClass) (firstSleep: int, secondSleep: int) =
    async {
        Thread.Sleep( firstSleep*firstSleep*20 )
        let incremented = ac.IncrementTen()
        Thread.Sleep( secondSleep*secondSleep*20 )
        let result = incremented.GetResult()
        return result, DateTime.Now.Ticks
    }
```
```

```
```fsharp
let compareUnsafeExecution firstThreadSleeps secondThreadSleeps =
    let ac = new UnsafeAccessClass()
    let thread1 = [ asyncExecuteClass ac firstThreadSleeps;
                    asyncExecuteClass ac secondThreadSleeps ]
    let results = Async.RunSynchronously (Async.Parallel threadWork)
    if snd results.[0] <= snd results.[1] then
        [ "1st", (fst results.[0]); "2nd", (fst results.[1]) ]
    else
        [ "2nd", (fst results.[1]); "1st", (fst results.[0]) ]
```
```

# Let's example each of the possible output cases.

![](bbox=[0.1, 0.58, 0.15, 0.65])

```
```fsharp
// Execution Order: 1,1,2,2
let case1 = compareUnsafeExecution (1, 2) (3, 4)
// Execution Order: 2,2,1,1
let case2 = compareUnsafeExecution (3, 4) (1, 2)
// Execution Order: 1,2,1,2
let case3 = compareUnsafeExecution (1, 3) (2, 4)
// Execution Order: 2,1,2,1
let case4 = compareUnsafeExecution (2, 4) (1, 3)
// Execution Order: 1,2,2,1
let case5 = compareUnsafeExecution (1, 4) (2, 3)
// Execution Order: 2,1,1,2
let case6 = compareUnsafeExecution (2, 3) (1, 4)
```
```

```
```fsharp
val case1 : (string * int) list = [("1st", 10); ("2nd", 20)]
val case2 : (string * int) list = [("2nd", 20); ("1st", 20)]
val case3 : (string * int) list = [("1st", 20); ("2nd", 20)]
val case4 : (string * int) list = [("1st", 20); ("1st", 20)]
val case5 : (string * int) list = [("2nd", 20); ("1st", 20)]
val case6 : (string * int) list = [("1st", 20); ("2nd", 20)]
```
```