# DISPLAY 14.7 Execution of the Function search

a[0] 15
 a[1] 20
 a[2] 35
 a[3] 41
 a[4] 57
 a[5] 63
 a[6] 75
 a[7] 80
 a[8] 85
 a[9] 90

 first == 0
 mid == (0 + 9)/2
 last == 9
 Next

key is 63

 a[0] 15
 a[1] 20
 a[2] 35
 a[3] 41
 a[4] 57
 a[5] 63
 a[6] 75
 a[7] 80
 a[8] 85
 a[9] 90

 Not in this half
 first == 5
 mid == (5 + 9)/2
 last == 9

a[0] 15
 a[1] 20
 a[2] 35
 a[3] 41
 a[4] 57
 a[5] 63
 a[6] 75
 a[7] 80
 a[8] 85
 a[9] 90

 first == 5
 last == 6
 Not here

 mid == (5 + 6)/2 which is 5
 a[mid] is a[5] == 63
 found = true;
 location = mid;