+   - std::timed_mutex class provides mutex that allows timeout to be specified when acquiring mutex

+   - if mutex cannot be acquired in time specified, acquire operation fails (i.e., does not lock mutex) and error returned

+   - adds try_lock_for and try_lock_until member functions to try to lock mutex with timeout