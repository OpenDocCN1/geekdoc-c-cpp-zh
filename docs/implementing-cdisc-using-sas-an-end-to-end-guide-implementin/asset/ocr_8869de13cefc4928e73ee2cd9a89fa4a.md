WHILE loop parses this text string and outputs each PARAMCD/PARAM pair into separate XML tags.

+   Results that involve multiple analysis variables should have those analysis variables separated by a comma. This DO-WHILE code parses the list of analysis variables into separate XML tags.

+   This section begins by verifying that the codelist metadata has unique codelist entries. Then the codelist.txt file is created with all of the codelist level metadata.

+   The final step is to concatenate all of the individual text files into an integrated define.xml for the SDTM or ADaM. This program was written to run in Microsoft Windows so these X commands might need to be modified to run on a different operating system.