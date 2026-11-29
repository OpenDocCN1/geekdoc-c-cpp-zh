```
K_THREAD_DEFINE ( thread_handler1_id, 1024, thread_handler1_task, NULL, NULL, NULL, 3, 0, 0);
```

The threads for each subscriber task are created at compile time using K_THREAD_DEFINE.

The code for main(), shown here, is fairly simple:

```
int main(void) {
    k_work_init(&wq_handler1.work, wq_dh_cb);
    k_work_init(&wq_handler2.work, wq_dh_cb);
    k_work_init(&wq_handler3.work, wq_dh_cb);
    struct version_msg *v = zbus_chan_msg(&version_chan);
    LOG_DBG("Sensor sample started, version %u.%u-%u%!\"",
            v->major, v->minor, v->build);
}
return 0;
}
```

It simply sets up the workqueue and then retrieves version information from the version channel and prints it out using LOG_DBG.

When this application is run, the output sent to the connected serial terminal will be something like the following:

```
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
I: Sensor msg processed by CALLBACK fh1: temp = 10, press = 1,
humidity = 100
I: Sensor msg processed by CALLBACK fh2: temp = 10, press = 1,
humidity = 100
I: Sensor msg processed by CALLBACK fh3: temp = 10, press = 1,
humidity = 100
I: Sensor msg processed by WORK QUEUE handler dh1: temp = 10,
press = 1, humidity = 100
I: Sensor msg processed by WORK QUEUE handler dh2:
temp = 10, press = 1, humidity = 100
```