
It may be perfectly clear to them in their context, but mean something completely different to the programmer who reads it. This kind of contextual ambiguity can also occur when customers and programmers are speaking face to face.

Sam (stakeholder): "OK, now these log files need to be backed up."
Paula: "OK, how often?"
Sam: "Daily."
Paula: "Right. And where do you want it saved?"
Sam: "What do you mean?"
Paula: "Do you want me to save it a particular sub-directory?"
Sam: "Yes, that'd be good."
Paula: "What shall we call it?"
Sam: "How about 'backup'?"
Paula: "Sure, that'd be fine. So we'll write the log file into the backup directory every day. What time?"
Sam: "Every day."
Paula: "No, I mean what time of day do you want it written?"
Sam: "Any time."
Paula: "Noon?"
Sam: "No, not during trading hours. Midnight would be better."
Paula: "OK, midnight then."
Sam: "Great, thanks!"
Paula: "Always a pleasure."

Later, Paula is telling her teammate Peter about the task.

Paula: "OK, we need to copy the log file into a sub-directory named backup every night at midnight."
Peter: "OK, what file name should we use?"
Paula: ".log-backup ought to do it."
Peter: "You got it."

In a different office, Sam is on the phone with his customer.

Sam: "Yes, yes, the log files will be saved."
Carl: "OK, it's vital that we never lose any logs. We need to go back through all those log files, even months or years later, whenever there's an outage, event, or dispute."
Sam: "Don't worry, I just spoke to Paula. She'll be saving the logs into a directory named backup every night at midnight."
Carl: "OK, that sounds good."

I presume you've detected the ambiguity. The customer expects all log files to be saved, and Paula simply thought they wanted to save last night's log file. When the customer goes looking for months' worth of log file backups, they'll just find last night's.

In this case both Paula and Sam dropped the ball. It is the responsibility of professional developers (and stakeholders) to make sure that all ambiguity is removed from the requirements.

This is hard, and there's only one way I know how to do it.

## ACCEPTANCE TESTS

The term acceptance test is overloaded and overused. Some folks assume that these are the tests that users execute before they accept a release. Other folks think these are QA tests. In this chapter we will define acceptance tests as tests written by a collaboration of the stakeholders and the programmers in order to define when a requirement is done.

## THE DEFINITION OF "DONE"

One of the most common ambiguities we face as software professionals is the ambiguity of "done." When a developer says he's done with a task, what does that mean? Is the developer done in the sense that he's ready to deploy the feature with full confidence? Or does he mean that he's ready for QA? Or perhaps he's done writing it and has gotten it to run once but hasn't really tested it yet.

I have worked with teams who had a different definition for the words "done" and "complete." One particular team used the terms "done" and "done-done."

Professional developers have a single definition of done: Done means done. Done means all code written, all tests pass, QA and the stakeholders have accepted. Done.

But how can you get this level of done-ness and still make quick progress from iteration to iteration? You create a set of automated tests that, when they pass, meet all of the above criteria! When the acceptance tests for your feature pass, you are done.

Professional developers drive the definition of their requirements all the way to automated acceptance tests. They work with stakeholders and QA to ensure that these automated tests are a complete specification of done.

Sam: "OK, now these log files need to be backed up."
Paula: "OK, how often?"
Sam: "Daily."
Paula: "Right. And where do you want it saved?"
Sam: "What do you mean?"
Paula: "Do you want me to save it a particular sub-directory?"
Sam: "Yes, that'd be good."
Paula: "What shall we call it?"
Sam: "How about 'backup'?"
Tom (tester): "Wait, backup is too common a name. What are you really storing in this directory?"
Sam: "The backups."
Tom: "Backups of what?"
Sam: "The log files."
Paula: "But there's only one log file."
Sam: "No, there are many. One for each day."
Tom: "You mean that there is one active log file, and many log file backups?"

Sam: "Of course."

Paula: "Oh! I thought you just wanted a temporary backup."

Sam: "No, the customer wants to keep them all forever."

Paula: "That's a new one on me. OK, glad we cleared that up."

Tom: "So the name of the sub-directory should tell us exactly what's in it."

Sam: "It's got all the old inactive logs."

Tom: "So let's call it old_inactive_logs."

Sam: "Great."

Tom: "So when does this directory get created?"

Sam: "Huh?"

Paula: "We should create the directory when the system starts, but only if the directory doesn't already exist."

Tom: "OK, there's our first test. I'll need to start up the system and see if the old_inactive_logs directory is created. Then I'll add a file to that directory. Then I'll shut down, and start again, and make sure both the directory and the file are still there."

Paula: "That test is going to take you a long time to run. System start-up is already 20 seconds, and growing. Besides, I really don't want to have to build the whole system every time I run the acceptance tests."

Tom: "What do you suggest?"

Paula: "We'll create a SystemStarter class. The main program will load this starter with a group of StartupCommand objects, which will follow the Command pattern. Then during system start-up the SystemStarter will simply tell all the StartupCommand objects to run. One of those StartupCommand derivatives will create the old_inactive_logs directory, but only if it doesn't already exist."

Tom: "Oh, OK, then all I need to test is that StartupCommand derivative. I can write a simple FitNesse test for that."

Tom goes to the board.

"The first part will look something like this":

```
given the command LogFileDirectoryStartupCommand
given that the old_inactive_logs directory does not exist
```

```
when the command is executed
then the old_inactive_logs directory should exist
and it should be empty
```

"The second part will look like this":

```
given the command LogFileDirectoryStartupCommand
given that the old_inactive_logs directory exists
and that it contains a file named x
When the command is executed
Then the old_inactive_logs directory should still exist
and it should still contain a file named x
```

Paula: "Yeah, that should cover it."
Sam: "Wow, is that all that really necessary?"
Paula: "Sam, which of these two statements isn't important enough to specify?"
Sam: "I just mean that it looks like a lot of work to think up and write all these tests."
Tom: "It is, but it's no more work than writing a manual test plan. And it's much more work to repeatedly execute a manual test."

## COMMUNICATION

The purpose of acceptance tests is communication, clarity, and precision. By agreeing to them, the developers, stakeholders, and testers all understand what the plan for the system behavior is. Achieving this kind of clarity is the responsibility of all parties. Professional developers make it their responsibility to work with stakeholders and testers to ensure that all parties know what is about to be built.

## AUTOMATION

Acceptance tests should _always_ be automated. There is a place for manual testing elsewhere in the software lifecycle, but _these_ kinds of tests should never be manual. The reason is simple: cost.

Consider the image in Figure 7-1. The hands you see there belong to the QA manager of a large Internet company. The document he is holding is the _table of_ contents for his manual test plan. He has an army of manual testers in off-shore locations that execute this plan once every six weeks. It costs him over a million dollars every time. He's holding it out for me because he's just come back from a meeting in which his manager has told him that they need to cut his budget by 50%. His question to me is, "Which half of these tests should I not run?"

![](img/e41fd9f94a7cba9b9b3ae7c42bab1063_136_0.png)

Figure 7-1 Manual test plan

To call this a disaster would be a gross understatement. The cost of running the manual test plan is so enormous that they have decided to sacrifice it and simply live with the fact that they won't know if half of their product works!

Professional developers do not let this kind of situation happen. The cost of automating acceptance tests is so small in comparison to the cost of executing manual test plans that it makes no economic sense to write scripts for humans to execute. Professional developers take responsibility for their part in ensuring that acceptance tests are automated.
