# Handling Multiple Data Items and Multiple Inputs

Use cases involving handling multiple data items and multiple inputs in a timely manner can be very challenging. One way of handling such a situation is a pattern in which there is a daemon task that has multiple data input sources (tasks generating input data) and multiple event input sources (ISRs generating input data), and an event register is used with a given input being assigned to a given bit in the event register, a counting semaphore is used for event accumulation (one for each event input source), and a message queue is used for each data source. In this scenario, a data producer puts a message in its message queue and sets the corresponding bit in the event register. The ISR increments its counting semaphore and sets its corresponding bit in the event register.

A pseudocode snippet corresponding to a scenario involving one daemon, one timer ISR, and one data producer illustrates the key features of implementing this kind of pattern.

```
while( have_events = wait for events from event_register )
    if ( have_events & DATA_EVENT )
        while( fetch message from message_queue )
            process message
        end while
    end if

    if ( have_events & TIMER_EVENT )
        counter = 0
        disable ( interrupts )
        while ( acquire ( counting_semaphore ) )
            counter = counter + 1
        end while
        enable ( interrupts )
        if ( counter > MAX_COUNT )
```