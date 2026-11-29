![](bbox=[0.035, 0.135, 0.625, 0.475])

Figure 25. The match marker pointing to where MacWrite II found "B<".

Steps 7-13 of the algorithm depend on steps 4-6 being successful, so steps 4-6 appear as condition steps in the second trigger. The user starts recording the second trigger by recording that the flag should be TRUE as the first step. Steps 4-6 are recorded using direct manipulation just as in the previous examples, and marker#1 is used to remember the location as required by step 5. Figure 25 shows the match marker after the search of step 4 has been recorded. The user records steps 7-13 taking special care that the base marker is correctly set for each action. The user records a final action step that sets the flag back to FALSE and selects Finish Trigger from the Triggers Menu. Once the user invokes the Triggers program, all instances of text in the file surrounded by "B<" and ">" are changed to bold.

# Limitations

The device-level programming in the user interface approach adopted by Triggers has limitations. One limitation is that devices represent data at a low level that does not map directly to the user's goals. The user must map these low-level constructs up to their high-level goals, which in itself is not much of a problem—users do this quite well when they accomplish tasks manually. The problem is for the users to find an algorithmic mapping, which users are not so practiced at. Sometimes the ambiguities of device-level representations make algorithmic mappings impossible.