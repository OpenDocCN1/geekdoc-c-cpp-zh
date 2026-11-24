To: "Mary Smith: Personal Account" <smith@home.example>
From: John Doe <jdoe@machine.example>
Subject: Re: Saying Hello
Date: Fri, 21 Nov 1997 11:00:00 -0600
Message-ID: <abcd.1234@local.machine.tld>
In-Reply-To: <3456@example.net>
References: <1234@local.machine.example> <3456@example.net>

---

This is a reply to your reply.

---

Basically, we have abbreviated the file by throwing most of the information away and eased the analysis by terminating each message by a line containing just `----` (four dashes). We will write a small "toy application" that finds all messages sent by "John Doe" and write out their "Subject." If we can do that, we can do many interesting things.

First, we must consider whether we want random access to the data or just to analyze it as it streams in an input stream. We choose the former because in a real program, we would probably be interested in several senders or in several pieces of information from a given sender. Also, it's actually the harder of the two tasks, so it will allow us to examine more techniques. In particular, we get to use iterators again.

Our basic idea is to read a complete mail file into a structure (which we call a `Mail file`). This structure will hold all the lines of the mail file (in a `vector<string>`) and indicators of where each individual message starts and ends (in a `vector<Message>`):

Mail file:

![](bbox=[0.12, 0.66, 0.78, 0.95])