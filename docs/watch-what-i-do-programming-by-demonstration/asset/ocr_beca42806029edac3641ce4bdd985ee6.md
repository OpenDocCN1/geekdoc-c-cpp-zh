Contributed by Richard Potter

# Generic base functionality

+   - addition, subtraction
+   - some way to access a list of integers (e.g. linked list, array, stream)

# Task description

Assume there is an ordered list of files on a hard disk and that all the files are to be copied in the same order to floppy disks. Fit as many files as possible onto each disk. A single file is not to be split across two disks.

The task is to compute the number of floppy disks required to hold a given set of files. Assume that each floppy has the same storage capacity.

# Sample data

Size of Floppy: 30 blocks
List of file sizes (in blocks): 6 18 6 21 9 3 18 12 24
The answer should be: [6 18 6] [21 9] [3 18] [12] [24] = 5 disks.

# Interesting aspects

This task is interesting because it is a pain to program in most any language owing to numerous opportunities for off-by-one errors. Still, doing it by hand is trivial — circle the groups of files to be put on each disk and then count the circles. Trickily algorithmically, but intuitively easy to demonstrate on data, this task hints that PBD may be useful in mainstream programming.

When I first encountered this task, my reaction was to try to find a simple solution using the APL programming language. but none of APL's powerful array operators made it any easier. It would be interesting to identify if there are any generic operators that make automating this task easier.

# Variation on the task

An interesting, realistic variation is to pick a real computer system and compute the number of floppies required to hold the files in an actual directory when copied in alphabetical order. Then the challenge of having the PBD system access the file sizes from the operating system enters into the problem. Moreover, some files may be too big, necessitating error messages.