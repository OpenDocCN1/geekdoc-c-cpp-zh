This allows for a no-cost method of sending SMS messages to the device. These messages can be delivered at a very quick pace, many per second.

# Monitoring SMS

You now have just about everything you need to fuzz the iOS SMS implementation. The final missing component is the monitoring. At the very least, you need to check for crashes of CommCenterClassic (and other processes). You do this by watching for Crash Reporter logs.

Before a test case is sent, the logs should be cleaned of previous problems by sshing to the device. Make sure to set up public key authentication so that no password is required from the fuzzing machine:

```
def clean_logs(ip):
    commcenter =
    '/private/var/logs/CrashReporter/LatestCrash.plist'
    springboard =
    '/private/var/mobile/Library/Logs/CrashReporter/LatestCrash.plist'
    command = " ssh root@%+ip+ 'rm -rf %s 2>/dev/null; rm -rf %s 2>/dev/null; rm -rf c = os.popen(command)' % (commcenter, springboard)
c = os.popen(command)
```

SpringBoard is checked, as well as CommCenter, because during fuzzing it sometimes crashes since it actually displays the message. Notice that the logs reside on the iPhone and not on the desktop running the fuzzer, which is why it is necessary to use ssh to look for and read them. After the test case, it is necessary to check to see if anything showed up in the logs.

```
def check_for_crash(test_number, ip):
    time.sleep(3)
    commcenter =
    '/private/var/logs/CrashReporter/LatestCrash.plist'
    springboard =
    '/private/var/mobile/Library/Logs/CrashReporter/LatestCrash.plist'
    command = " ssh root@%+ip+ 'cat %s 2>/dev/null; cat %s 2>/dev/null;" % (commcenter, springboard)
    c = os.popen(command)
    crash = c.read()
    if crash:
        clean_logs()
        print "CRASH with %d" % test_number
        print crash
        print "\\n\\n"
        time.sleep(60)
    else:
        print '.',
    c.close()
```

You could leave it at that and check for crashes. However, to be completely sure that the CommCenterClassic is still appropriately processing incoming