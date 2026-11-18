```
42 *
43 * Grab both resources and then do the work.
44 *     (but slightly different work from
45 *     process_1)
46 *
47 ****************************************************************************************/
48 static void process_2(void)
49 {
50     while (1) {
51         wait_for_work();
52         pthread_mutex_lock(&resource2);
53         pthread_mutex_lock(&resource1);
54         do_work();
55         pthread_mutex_unlock(&resources1);
56         pthread_mutex_unlock(&resource2);
57     }
58 }
59 
60 int main()
61 {
62     int status; /* Status of last system call */
63 
64 /* Information on the status thread */
65 pthread_t thread1;
66 
67 status = pthread_create(&thread1,
68                     NULL, process_1, NULL);
69 
70 if (status != 0) {
71     perror
72         "ERROR: Thread create failed:\n ");
73     exit (8);
74 }
75 
76 process_2();
77 return (0);
78 }
```