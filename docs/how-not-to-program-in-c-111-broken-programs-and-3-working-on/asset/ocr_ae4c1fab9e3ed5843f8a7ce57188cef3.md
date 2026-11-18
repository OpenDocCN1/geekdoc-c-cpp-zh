```
84 {
85     while (1) {
86         // The current cd level
87         int level = wait_for_cd_change();
88         if (level) {
89             flags |= CD_SIGNAL;
90         } else {
91             flags &= ~CD_SIGNAL;
92         }
93     }
94 }
95
96 int main()
97 {
98     int status; // Status of last system call
99
100     // Information on the status thread
101     pthread_t input_thread;
102
103     status = pthread_create(&input_thread,
104                            NULL, do_input, NULL);
105
106     if (status != 0) {
107         perror(
108             "ERROR: Thread create failed:\n ");
109         exit(8);
110     }
111
112     do_signals();
113     return(0);
114 }
```

(Next Hint 22. Answer 52.)

> The chief cause of problems is solutions.