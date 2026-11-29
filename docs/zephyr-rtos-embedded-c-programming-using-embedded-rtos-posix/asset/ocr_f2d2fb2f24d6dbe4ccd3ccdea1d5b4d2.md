```
uint32_t led;
uint32_t cnt;
};
```

# # FIFOs in Zephyr

A Zephyr FIFO is a kernel object that implements a (FIFO) queue that can be used by threads and ISRs to add and remove data items of any size. The main (typical) use of a FIFO is to asynchronously transfer data items of arbitrary size in a “first in, first out” manner. The FIFO queue is implemented as a linked list that, on initialization, is empty. Because the first word of a data item is a pointer to the next item in the queue, FIFO data items must be aligned on a word boundary. The FIFO read operation k_fifo_get() is a blocking operation whose blocking behavior is defined by the second argument passed to k_fifo_get(). The possible blocking behaviors are to return at once, block for some specified amount of time, and block forever. The Zephyr FIFO API consists of the functions/MACROS K_FIFO_DEFINE, k_fifo_init(), k_fifo_alloc_put(), k_fifo_put(), k_fifo_put_list(), k_fifo_put_slist(), and k_fifo_get(), and these are described in the Zephyr documentation.

The Zephyr threads example (zephyr/samples/basic/threads/) defines the application threads at compile time by including the following macro calls inside main.c:

```
K_THREAD_DEFINE(blinko_id, STACKSIZE, blinko, NULL, NULL, NULL,
PRIORITY, 0, 0);
K_THREAD_DEFINE(blink1_id, STACKSIZE, blink1, NULL, NULL, NULL,
PRIORITY, 0, 0);
K_THREAD_DEFINE(uart_out_id, STACKSIZE, uart_out, NULL, NULL,
NULL, PRIORITY, 0, 0);
```