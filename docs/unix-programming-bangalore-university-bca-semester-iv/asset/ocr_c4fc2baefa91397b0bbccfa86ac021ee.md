Ctrl d

Job 804518760.a at Fri Jan 22 17:00:00 IST 2010

The job-id always terminates with a ‘a’ indicating that this job was submitted using the at command. On submitted this way, the message would be echoed on our terminal at 5:00PM sharp.

**Note:** It is necessary to redirect the output of clear and echo to our ‘tty’; otherwise the output of these commands would arrive as mail from the cron daemon.

There are two options available with the at command. They are –

+   - ??-l : For listing jobs and
+   - ??-r : For removing jobs.

While removing a submitted job its job-id should be mentioned.

# **Example 2:** $ at –r 804518760.a

Would remove the job ‘804518760.a’ from the job queue.

Following are some of the specifications that can be used with at.

+   - $at 0815am Jan 10
+   - $at 9:15am Jan 12
+   - $at now + 10 minutes
+   - $at now + 1 day
+   - $at 7pm Monday next week

Another way of executing the at command. Instead of specifying the commands at the prompt, here we would make at read them from a file and then execute them.

In this method we first create a commands file.

```
$cat > myfile
Clear
Who am i
Echo "hi keeps visiting to Vivekananda Degree College"
Ctrl d
```

# **Example 3:** $at 5PM< myfile

Job 80478180.a at Fri Jan 22 17:00:00 IST 2010

Now the at command will read the commands from myfile and execute them at 5 PM. since we have not redirected the output to our terminal it would be mailed to us by cron.