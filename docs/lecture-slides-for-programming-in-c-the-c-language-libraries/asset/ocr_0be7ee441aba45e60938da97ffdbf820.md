# Data Race

data_race.cpp

```
#include <thread>
int x = 0;
int main() {
 std::thread t([&]{x = 42;});
 x = 43;
 t.join();
}
```

program output (truncated):

```
=================================================================
WARNING: ThreadSanitizer: data race (pid=10305)
  Write of size 4 at 0x000001553848 by thread T1:
    #0 main::$_0::operator()() const data_race.cpp:4:22 (data_race+0x4bfc81)
    #1 void std::__invoke_main::_S_0 ()>>::operator()<std::_Invokable_t<...>>()
    linux/4.9.2/.../include/c++/4.9.2/functional:1699:18 (data_race+0x4bfbf8)
    #2 std::_Bind_simple_main::$_0 ()>::operator()()
    /usr/lib/gcc/x86_64-redhat-linux/4.9.2/.../include/c++/4.9.2/functional:1688:16 (data_race+0x4bfb98)
    #3 std::thread::_Impl<std::_Bind_simple_main::$_0 ()> >::_M_run()
    /usr/lib/gcc/x86_64-redhat-linux/4.9.2/.../include/c++/4.9.2/thread:115:13 (data_race+0x4bf94c)
    #4 execute_native_thread_routine /gcc-7.1.0/build/x86_64-pc-linux-gnu/libstdc++-v3/src/c++11/.../src/c++11/.../src/libstdc++-v3/src/c++11/thread.cc:110 (libstdc++.so.6+0xba46f)
Previous write of size 4 at 0x000001553848 by main thread:
  #0 main data_race.cpp:5:4 (data_race+0x4be2ce)
  Location is global 'x' of size 4 at 0x000001553848 (data_race+0x000001553848)
  Thread T1 (tid=10310, running) created by main thread at:
    #0 pthread_create /llvm-clang-4.0.0/src/projects/compiler-rt/lib/tsan/rtl/tsan_interceptors.cc:897 (
      data_race+0x44f9b8)
    #1 __gthread_create (gcc-7.1.0/build/x86_64-pc-linux-gnu/libstdc++-v3/include/x86_64-pc-linux-gnu/bits/
      gthr-default.h:662 (libstdc++.so.6+0xba5b2)
    #2 std::thread::_M_start_thread(std::shared_ptr<std::thread::_Impl_base>, void (*)()) /gcc-7.1.0/build/
      x86_64-pc-linux-gnu/libstdc++-v3/src/c++11/.../src/libstdc++-v3/src/c++11/thread.cc:191
      (libstdc++.so.6+0xba5b2)
    #3 main data_race.cpp:4:14 (data_race+0x4be2bd)
SUMMARY: ThreadSanitizer: data race data_race.cpp:4:22 in main::$_0::operator()() const
```