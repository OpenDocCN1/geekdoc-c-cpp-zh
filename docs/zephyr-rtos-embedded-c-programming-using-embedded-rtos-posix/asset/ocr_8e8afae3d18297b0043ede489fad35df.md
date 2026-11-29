California Institute of Technology) as reference. As regards functional safety, the aim is to follow IEC 61508: 2010 (SIL 3 initially, eventually aiming to get to SIL 4). IEC 61508 is widely used by companies developing robotics systems and autonomous vehicles.

Writing embedded C code that conforms to MISRA guidelines is, these days, a widely accepted practice. Issues with MISRA and open source code that arise include the following:

+   - Some rules are very controversial; how to deal with those?
+   - Deciding which guidelines to deviate from and why
+   - MISRA C is proprietary; how can it be made more widely available?
+   - Finding the “open source” tools that check code and integrating these with CI

An example of a MISRA rule that is widely followed in embedded systems development is the following Rule 15.5 - A function should have a single point of exit at the end:

+   - Most readable structure
+   - Less likelihood of erroneously omitting function exit code
+   - Required by many safety standards
+   - IEC 61508
+   - ISO 26262