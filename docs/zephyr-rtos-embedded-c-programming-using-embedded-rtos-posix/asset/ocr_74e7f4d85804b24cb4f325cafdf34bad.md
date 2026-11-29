submitted work item. This prevents a cooperative workqueue thread from starving out other threads.

A workqueue has to be initialized before it can be used. Initialization sets the queue to empty and spawns that workqueue’s thread. A workqueue thread runs forever and sleeps when there are no work items in its queue work items.

The “work” that is submitted to a workqueue is a “work handler” function. No explicit mechanism is provided for passing data to a work handler. One way in which data can be passed to a work handler is to place the work item inside a data structure that contains the data to be used by the work item. The data in the structure can, then, be accessed using the Zephyr CONTAINER_OF() macro, which is defined in include/zephyr/sys/util.h as follows:

```
#define CONTAINER_OF(ptr, type, field) \
((type *)((char *)(ptr) - offsetof(type, field)))
```

The offsetof() macro is part of the ANSI C library and can be found in stddef.h. It is used to obtain the offset (in bytes) of a given member of a struct or union type. It takes two parameters: first a structure name and secondly the name of a member inside that structure.

A Zephyr application already has a system workqueue, which can be used without having to create an application-specific workqueue. In an application, the system workqueue stack size can be configured by setting the value of CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE to an appropriate value.

The following code snippet demonstrates how to place a work item in the system workqueue in response to a button press.

```
/*Define a button press work handler function */
void button_press_work_handler(struct k_work *work) {
    button_press_response();
}
```