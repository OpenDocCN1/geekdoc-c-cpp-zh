# Listing 3.1 (continued)

```
case 0: // Just show state
    get_state();
    break;

case 1: // Try a given passcode
    get_state();
    try_passcode(passcode);
    set_state();
    break;

case 2: // Brute force numeric passcode
    get_state();

    for (i = 0; i < 10000; i++) {
        char pc[5];
        sprintf(pc, "%04d", i);

        if (try_unlock(pc) == 0) {
            printf("Success! PINCODE %s\\n", pc);
            break;
        }
    }

    get_state();

    break;
}

[pool release];

return 0;
}
```

By timing how long each guess takes, you can calculate the on-device cracking rate and use it to gauge the strength of various passcode complexities. On the iPhone 4, the passcode-guessing rate is roughly 918 guesses per second. This means that, at worst, a four-digit passcode will be guessed in 18 minutes. The worst-case passcode guessing times on an iPhone 4 for passcodes of various lengths and complexity requirements are shown in Table 3.3. The “alphanumeric” level of complexity assumes that the passcode is made up from characters among the 10 digits and both upper- and lower-case letters. The “complex” level of complexity adds in the 35 symbol characters available on the iOS keyboard. Because the passcode must be attacked on the device on which it was created, you can see that a six-digit alphanumeric passcode is pretty strong against a brute-force attack. Keep in mind that an intelligent dictionary attack may be much more efficient.