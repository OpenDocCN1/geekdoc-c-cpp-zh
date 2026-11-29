associated with the other thread. The two threads, each one running the code shown, will bring about the “interleaving” of the threads, via mutually interdependent calls to k_sem_take() and k_sem_give().

```
#include <zephyr.h>
#include <sys/printk.h>/* size of stack area used by each thread */
#define STACKSIZE 1024
#define PRIORITY 7
#define SLEEPTIME 500
void helloLoop (const char *my_name, struct k_sem *my_sem,
struct k_sem *other_sem) {
	const char *tname;
	uint8_t cpu;
	struct k_thread *current_thread;
	while (true) {
		k_sem_take(my_sem, K_FOREVER);
		current_thread = k_current_get();
		tname = k_thread_name_get(current_thread);
		cpu = 0;
		if (tname == NULL) {
			printk("%s: Hello World from cpu %d
on %s!\n",
				my_name, cpu, CONFIG_BOARD);
		} else {
			printk("%s: Hello World from cpu %d
on %s!\n",
				tname, cpu, CONFIG_BOARD);
		}
		k_busy_wait(100000);
		k_sem_give(other_sem);
	}
}
```