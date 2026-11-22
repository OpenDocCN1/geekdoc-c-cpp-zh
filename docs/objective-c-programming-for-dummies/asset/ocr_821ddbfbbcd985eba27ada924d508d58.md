![](bbox=[0.206, 0.122, 0.903, 0.475])

Figure 8-5: Runtime error.

# Dealing with logic errors

When a program doesn't do what it is supposed to, people tend to blame the problem on the computer. “The computer gave me the wrong answer.” Well, computers are actually blameable creatures; they do what they are told to do, and they do that with a vengeance. If you were to tell a computer to go jump off a cliff, it would. It does exactly, and I mean exactly, what you tell it to do — over and over and over again. When you have a logic error, the problem is not that the computer didn’t do what you told it to, the problem is that it did. You just told it to do the wrong thing. Another possibility is that you may have forgotten to tell it to do something, like initialize an object for example. In Figure 8-6, everything looks fine — not a compiler error in sight (ignore the highlighted line for a second).

The problem is that the output looks a little screwy:

```
Converting 100.00 US dollars into foreign currency
leaves $1100.00
Converting 200.00 US dollars into foreign currency
leaves $1300.00
Charging 100.00 in foreign currency leaves $1175.00
Converting 100.00 US dollars into foreign currency
leaves $2100.00
Charging 100.00 in foreign currency leaves $1950.00
```