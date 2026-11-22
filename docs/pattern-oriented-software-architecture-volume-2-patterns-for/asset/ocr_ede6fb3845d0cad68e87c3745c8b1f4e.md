The structure of the Monitor Object pattern is illustrated in the following class diagram:

![](bbox=[0.21, 0.14, 0.75, 0.35])

# Dynamics

The collaborations between participants in the Monitor Object pattern divide into four phases:

+   - Synchronized method invocation and serialization. When client thread T1 invokes a synchronized method on a monitor object, the method must first acquire the object's monitor lock. A monitor lock cannot be acquired as long as another synchronized method in thread T2 is executing within the monitor object. In this case, client thread T1 will block until the synchronized method acquires the lock. Once the synchronized method called by T1 has finished executing, the monitor lock is released so that other synchronized methods called by other threads can access the monitor object.
+   - Synchronized method thread suspension. If a synchronized method must block or cannot otherwise make immediate progress, it can wait on one of its monitor conditions. This causes it to "leave" the monitor object temporarily [Hoare74]. The monitor object implementation is responsible for ensuring that it is in a stable state before switching to another thread. When a synchronized method leaves the monitor object, the client's thread is suspended on that monitor condition and the monitor lock is released atomically by the operating system's thread scheduler. Another synchronized method in another thread can now execute within the monitor object.
+   - Monitor condition notification. A synchronized method can notify a monitor condition. This operation awakens the thread of a synchronized method that had suspended itself on the monitor