```
17    // Copy the partial result
18    upcxx::copyin>(rowMes, upcxx::global_ptr<int>)
19        &{OutImage.get()}[iterRow*cols],
20        cols);
21
22    busyY[th] = false;
23    }
24
25    int main(int argc, char *argv[]){
26    // Initialize UPC++
27    upcxx::init(argc, &argv);
28
29    int numT = upcxx::rankN();
30    int myId = upcxx::myrank();
31
32    if(numT != 1){
33    std::cout << "ERROR: More than 1 thread is required for this
34    master-slave approach" << std::endl;
35    exit(1);
36    }
37
38    if(argc < 4){
39    // Only the first process prints the output message
40    if(!MYTHREAD){
41    std::cout << "ERROR: The syntax of the program is
42    ,/mandel rows cols maxIter" << std::endl;
43    }
44    exit(1);
45    }
46
47    int rows = atoi(argv[1]);
48    int cols = atoi(argv[2]);
49    int maxIter = atoi(argv[3]);
50
51    if(rows < 0){
52    // Only the first process prints the output message
53    if(!myId){
54    std::cout << "ERROR: 'rows' must be higher than 0"
55    << std::endl;
56    exit(1);
57    }
58    }
59
60    if(cols < 0){
61    // Only the first process prints the output message
62    if(!myId){
63    std::cout << "ERROR: 'cols' must be higher than 0"
64    << std::endl;
65    exit(1);
66    }
67    }
68    if(maxIter < 0){
69    // Only the first process prints the output message
```