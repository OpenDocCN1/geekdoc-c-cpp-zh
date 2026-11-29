Dispatch execution level (WdfExecutionLevelDispatch) means that KMDF can invoke the callbacks from any IRQL up to and including DISPATCH_LEVEL. This setting does not force all callbacks to occur at DISPATCH_LEVEL. However, if a callback requires synchronization, KMDF uses a spin lock, which raises IRQL to DISPATCH_LEVEL. Drivers can set dispatch execution level but nevertheless ensure that some tasks are performed at PASSIVE_LEVEL by using work items (WDFWORKITEM objects). Work item callbacks are always invoked at PASSIVE_LEVEL in the context of a system thread.

By default, an object inherits its execution level from its parent object. The default execution level for the WDFDRIVER object is WdfExecutionLevelDispatch.

# 7.4.3 Locks

In addition to internal synchronization, synchronization scope, and execution level, KMDF provides the following additional ways for a driver to synchronize operations:

+   - Acquire the lock that is associated with a device or queue object.
+   - Create and use additional, KMDF-defined, driver-created lock objects.

Driver code that runs outside an event callback sometimes must synchronize with code that runs inside an event callback. To accomplish this synchronization, KMDF provides methods (WdfObjectAcquireLock and WdfObjectReleaseLock) through which the driver can acquire and release the internal framework lock that is associated with a particular device or queue object.

Given the handle to a device or queue object, WdfObjectAcquireLock acquires the lock that protects that object. After acquiring the lock, the driver can safely access the object context data or properties and can perform other actions that affect the object. If the driver has set WdfExecutionLevelPassive for the object (or if the object has inherited this value from its parent), KMDF uses a PASSIVE_LEVEL synchronization primitive (a fast mutex) for the lock. If the object does not have this constraint, use of the lock raises IRQL to DISPATCH_LEVEL and, while