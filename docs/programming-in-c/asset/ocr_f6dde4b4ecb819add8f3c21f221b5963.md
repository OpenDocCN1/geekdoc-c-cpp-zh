```
from thread2
from thread2
the number 4 is an even number
from thread2
from thread2
the number 2 is an even number
from thread2
```

Note that all steps in thread1 have been executed before control passes to thread2 because the entire for loop have been enclosed within lock and unlock. So the Sleep() function is also not able to help to alternate between threads.

Now let us aim at fine grained threading. For that to happen we have to lock before each statement is executed and unlock after it is completed. Thus before execution of each statement with different i and j values we will lock and after it is executed we will unlock. This can be called as fine grained threading. The program below implements fine grained threading with mutex.

```
//Example E19x6.c
//step-wise synchronization using mutex
#include<stdio.h>
#include<stdlib.h>
#include<unistd.h>
#include<pthread.h>
#include<Windows.h>
int main()
{
    pthread_mutex_t a_lock=PTHREAD_MUTEX_INITIALIZER;
    void * task1(void* x)
    {
        int i=0;
        for( i=0;i<7;i++){
            Sleep(1000);
            pthread_mutex_lock(&a_lock);
            printf("from thread1 i=%d\n", i);
            pthread_mutex_unlock(&a_lock);
        }
    }
    void * task2(void* y){
        int j=0;
        for(j=16; j>0; j--){
            Sleep(1000);
            pthread_mutex_lock(&a_lock);
            printf("from thread2 \n");
            if((j%2)==0)printf("the number %d is an even number\n", j);
            pthread_mutex_unlock(&a_lock);
        }
    }
    pthread_t th1;
    pthread_t th2;
    if (pthread_create(&th1, NULL, task1, NULL)==-1)
```