```
)
}
/* 0xFFFF07AE */
void replace_addrs_on_all_stacks(void *match20mb, void *replace_base) {
    thread_ptr = tx_thread_created_ptr; /* [R4] */
/* i is stored in [SP]
 * tx_thread_created_count is in R7
 * thread_ptr is in R4
 */
for(i = 0; i < tx_thread_created_count; i++) {
        replace_addrs_on_stack(thread_ptr->tx_thread_stack_start,
                                thread_ptr->tx_thread_stack_end,
                                match20mb, replace_base)
        thread_ptr = thread_ptr->next;
    }
}
```

The replace_addrs_on_all_stacks function is used to correct the addresses of all return addresses on the stacks of all threads. Every return address pointing into the TCM is rewritten to an address in flash memory; these are the memory locations from which the code copied by the scarter-loader into the TCM originates.

The lessons you learned from ultrasn0w will be of great advantage if you choose to develop a remote exploit for the iPhone4.

# An Overflow Exploitable Over the Air

This section analyzes the CVE-2010-3832 vulnerability and gives a proof-of-concept exploit for it. This vulnerability results from a memory corruption of a buffer due to a missing boundary check on the length of the TMSI in LOCATION UPDATING REQUESTS and TMSI REALLOCATION COMMANDS — functionalities related to Mobility Management. It affects all iOS devices' cellular service running versions prior to iOS 4.2. No interaction with the device is required from the user; the device simply has to come into the range of a malicious base station wishing to exploit this vulnerability.

Here we show you how to trigger this vulnerability and how to leverage the heap corruption to gain control over the program counter. We then show you how to turn on the auto-answer functionality of the iPhone by executing the handler for setting the S0 register. This allows an attacker to turn an iPhone into a remote listening device.

We investigate this bug on an iPhone 2G running iOS 3.1.3 with baseband firmware ICE 04.05.04_G. The description here is the story that was recovered from scattered notes on how the bug was originally found and exploited, modulo some boring dead ends that were removed. We have chosen the iPhone 2G over the more recent iPhone 4 for two reasons: First, because