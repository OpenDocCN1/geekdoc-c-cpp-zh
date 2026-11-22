NOTE

Note that the APP_alarmClock pointer has the generic type QActive*. The components only “know” the container as a generic active object; they don’t know its specific data structure or state-handler functions. This technique is called opaque pointer and is worth remembering for reducing dependencies among modules.

Listing 5.6 shows the declaration of the Alarm component (see Figure 5.10). Note that I don’t actually need to expose the state-handler functions in the alarm.h header file. Instead, I provide only the generic interface to the Alarm component as the macros Alarm_init() and Alarm_dispatch() to let the container initialize and dispatch events to the component, respectively. This approach insulates the container from the choice of the base class for the component. If later on I decide to derive Alarm from QHsm, for example, I need to change only the definitions of the Alarm_init() and Alarm_dispatch() macros; I don’t need to change the container code at all. Note that the macros are unnecessary in the C++ implementation due to the compatibility between the QHsm and QHsm interfaces, the container state-handler functions always dispatch events to the Alarm component in the same way by calling me->alarm_dispatch().

```
Listing 5.6 Alarm component declaration (file alarm.h)

#ifndef alarm_h
#define alarm_h
typedef struct AlarmTag {      /* the HSM version of the Alarm component */
   QFsm super;                /* derive from QFsm */
   uint32_t alarm_time;
} Alarm;
void Alarm_ctor(Alarm *me);
#define Alarm_init(me_)        QFsm_init   ((QFsm *) me_), (QEvent *)0)
#define Alarm_dispatch(me_, e_) QFsm_dispatch((QFsm *) me_, e_)
#endif /* alarm_h */
```

Listing 5.7 shows the implementation of the Alarm component state machine.