```
Proc ::= ...
   | Ag
```

```
Ag ::
   agent Id1 = Proc1 and ... and Idn = Proc_n in Proc
   | migrate to Val Proc
   | iflocal <Val > Val ! Val then Proc else Proc
   | wait Val ? Abs timeout Val -> Proc
   | terminate
```

# Figure 8.3
Nomadic Pict syntax extension.

```
<a>c!v \triangleq iflocal <a>c!v then () else ()
<a@s>c!v \triangleq agent _ = migrate to s <a>c!v in ()
c@a|v \triangleq location-independent output to channel c at agent a
```

# Figure 8.4
Nomadic Pict lower-level and higher-level communication.

Figure 8.3 illustrates the syntax of the low-level language. Processes are extended to include agents which can be created locally and referred to by a name, as well as migrated to sites. Communication with a local agent is modeled by sending a value over a channel of the agent. Local communication can be tried, and alternative processes may execute if it is successful or if it fails. Waiting for an input on a channel may time out, after which a separate process may execute. Syntactic sugar may be used for local and remote communication as illustrated in figure 8.4. Notice that the first two forms fail silently if the agent a is not located in the expected local site or site s respectively. A higher-level location-independent communication is used to encode communication irrespective of the current location or migration patterns of an agent.

# Example 8.1 An applet server can be encoded in Nomadic Pict as follows:

```
getApplet ?* [a s] =
   agent b =
      migrate to s
      ( ack@a!b | ... )
   in ()
```