```
import Foundation

let city = "Boston"
let trainName = "the Red Line"

var subwayStops = [
    // Stop name and busyness on a scale of 1-10
    ("Harvard Square", 6),
    ("Kendall / MIT", 5),
    ("Central Square", 7),
    ("Charles MGH", 4),
    ("Park Street", 10)
]

var passengers = 0

for i in 0..<subwayStops.count {
    var (stopName, busyness) = subwayStops[i]
    // New passengers boarding the train
    var board:Int
```