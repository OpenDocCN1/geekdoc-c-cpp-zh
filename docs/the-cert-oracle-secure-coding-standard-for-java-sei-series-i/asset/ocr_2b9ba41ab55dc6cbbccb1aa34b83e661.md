# Serialization (SER)

# Rules

| Rule | Page |
| :--- | :--- |
| SER00-J. Maintain serialization compatibility during class evolution | 528 |
| SER01-J. Do not deviate from the proper signatures of serialization methods | 531 |
| SER02-J. Sign then seal sensitive objects before sending them across a trust boundary | 534 |
| SER03-J. Do not serialize unencrypted, sensitive data | 541 |
| SER04-J. Do not allow serialization and deserialization to bypass the security manager | 546 |
| SER05-J. Do not serialize instances of inner classes | 549 |
| SER06-J. Make defensive copies of private mutable components during deserialization | 551 |
| SER07-J. Do not use the default serialized form for implementation-defined invariants | 553 |
| SER08-J. Minimize privileges before deserializing from a privileged context | 558 |
| SER09-J. Do not invoke overridable methods from the readObject method | 562 |
| SER10-J. Avoid memory and resource leaks during serialization | 563 |
| SER11-J. Prevent overwriting of externalizable objects | 566 |