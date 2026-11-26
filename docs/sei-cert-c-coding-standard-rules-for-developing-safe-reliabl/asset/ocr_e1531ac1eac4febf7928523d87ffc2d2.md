```
create_bank_account(&ba2, 1000);

arg1 = (transaction *)malloc(sizeof(transaction));
if (arg1 == NULL) {
    /* Handle error */
}
arg2 = (transaction *)malloc(sizeof(transaction));
if (arg2 == NULL) {
    /* Handle error */
}

arg1->from = ba1;
arg1->to = ba2;
arg1->amount = 100;

arg2->from = ba2;
arg2->to = ba1;
arg2->amount = 100;

/* Perform the deposits */
if (thrd_success
    != thrd_create(&thr1, deposit, (void *)arg1)) {
    /* Handle error */
}
if (thrd_success
    != thrd_create(&thr2, deposit, (void *)arg2)) {
    /* Handle error */
}

return 0;
}
```

# 14.6.2 Compliant Solution

This compliant solution eliminates the circular wait condition by establishing a predefined order for locking in the deposit() function. Each thread will lock on the basis of the bank_account ID, which is set when the bank_account struct is initialized.

```
#include <stdio.h>
#include <threads.h>

typedef struct {
    int balance;
    mtx_t balance_mutex;

    /* Should not change after initialization */
    unsigned int id;
} bank_account;

typedef struct {
    bank_account *from;
    bank_account *to;
```