Let's see how this works with the example shown in Program 5-19. When the Friends.txt file is opened by the statement in line 12, the read position for the file will be positioned as shown in Figure 5-19.

# Figure 5-19

![](bbox=[0.152, 0.195, 0.885, 0.265])

Keep in mind that when the >> operator extracts data from a file, it expects to read pieces of data that are separated by whitespace characters (spaces, tabs, or newlines). When the statement in line 15 executes, the >> operator reads data from the file's current read position, up to the \n character. The data that is read from the file is assigned to the name object. The \n character is also read from the file, but is not included as part of the data. So, the name object will hold the value "Joe" after this statement executes. The file's read position will then be at the location shown in Figure 5-20.

# Figure 5-20

![](bbox=[0.152, 0.452, 0.885, 0.522])

When the statement in line 18 executes, it reads the next item from the file, which is "Chris", and assigns that value to the name object. After this statement executes, the file's read position will be advanced to the next item, as shown in Figure 5-21.

# Figure 5-21

![](bbox=[0.152, 0.652, 0.885, 0.715])

When the statement in line 21 executes, it reads the next item from the file, which is "Geri", and assigns that value to the name object. After this statement executes, the file's read position will be advanced to the end of the file, as shown in Figure 5-22.

# Figure 5-22

![](bbox=[0.152, 0.842, 0.885, 0.912])