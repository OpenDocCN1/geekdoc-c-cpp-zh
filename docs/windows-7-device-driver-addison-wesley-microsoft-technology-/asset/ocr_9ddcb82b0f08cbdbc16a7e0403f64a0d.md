Plug and Play and power management (cont.)
UMDF notification, 70–71
UMDF support for, 31
WDF driver model including, 16
WDF support for, 20–22
Plug and Play and power management, in KMDF
counted UNICODE strings, 181
device enumeration and startup, 164
execution levels, 177–178
interactions of synchronization mechanisms, 179–180
I/O queues, 152–153
locks, 175–179
overview of, 163–164
parent dispatch, 180–181
power management, removal of filter DOs, 168–169
power down and removal of physical DOs, 169–170
safe defaults, 180
safe device naming techniques, 181
security, 180
startup sequence for function and filter DOs, 165–166
startup sequence for physical DOs, 166–167
support for, 629–630
surprise removal sequence, 170–172
synchronization issues, 173–175
synchronization scope, 175–177
WMI request handler, 172–173
Plug and Play callback interface, 47–48
policies
power management and, 244–245, 248–249
sample code for setting power policy, 249–250
polymorphic behavior, implementing in software object, 12
power down
callbacks for, 250–251
of filter DOs, 168–169
overview of, 167
of physical DOs, 169–170
self-managed I/O during device power down and removal, 314
surprise removal sequence, 170–172

UMDF device, 72–74
power management. See Plug and Play and power management
power up, callbacks for, 250–251
power-managed queues, UMDF, 59
PREFast debugging tool
source code analysis with, 196–197
UMDF drivers using, 76
WDF testing tool, 34–35
privileges, administrators, 180
programming I/O queues
buffered I/O and, 301–302
code for creating and initializing watchdog timer, 316–317
code for creating queues for device I/O control requests, 297–298
code for creating queues for read requests, 296–297
code for creating queues for write requests, 294–296
code for deleting watchdog timer, 320–321
code for finding requests, 304–308
code for handling device I/O requests, 299–301
code for reading/writing the registry, 309–312
code for restarting watchdog timer, 319–320
code for setting self-managed I/O callbacks, 315–316
code for starting watchdog timer, 317
code for stopping watchdog timer, 318
creating and configuring, 293–294
forwarding requests to queues, 302–303
handling requests from parallel queues, 298–299
implementing watchdog timers, 315
overview of, 291–293
reading/writing the registry, 308–309
retrieving requests from manual queues, 303–304
self-managed I/O device startup and restart, 313–314
self-managed I/O during device power down and removal, 314
watchdog timer for self-managed I/O, 312–313
programming KMDF drivers
creating objects, 220–221