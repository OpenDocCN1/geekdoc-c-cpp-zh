# Checkpoint

+   13.28 Describe the difference between the seekg and the seekp functions.
+   13.29 Describe the difference between the tellg and the tellp functions.
+   13.30 Describe the meaning of the following file access flags.
+   - ios::beg
+   - ios::end
+   - ios::cur
+   13.31 What is the number of the first byte in a file?
+   13.32 Briefly describe what each of the following statements does.
+   ```
+   file.seekp(100L, ios::beg);
+   file.seekp(-10L, ios::end);
+   file.seekg(-25L, ios::cur);
+   file.seekg(30L, ios::cur);
+   ```
+   13.33 Describe the mode that each of the following statements causes a file to be opened in.
+   ```
+   file.open("info.dat", ios::in | ios::out);
+   file.open("info.dat", ios::in | ios::app);
+   file.open("info.dat", ios::in | ios::out | ios::ate);
+   file.open("info.dat", ios::in | ios::out | ios::binary);
+   ```

# 13.8 Online Friendship Connections Case Study: Object Serialization

Online Friendship Connections is an online service that helps people meet and make new friends. People who want to join the club and use its services fill out a registration form, stating their names, age, contact information, gender, hobbies, personal interests, and other pertinent information about themselves. They also specify the qualities they are looking for in a new friend. The service will then try to get two people together if the personal information submitted indicates that there is a high probability of a good match.

# Object Serialization

Online Friendship Connections will store information about its members in files. Member information will be manipulated by a C++ program and will be stored in objects of appropriately designed classes. These objects may involve pointers to other objects, forming a network of objects whose structure must somehow be preserved when the data are stored to a file. This structure is then reconstructed when the data is read back from the file at a later time. The process of transforming complex networks of objects interconnected through pointers into a form that can be stored in a disk file (or on some other medium outside of central memory) is called object serialization.

In this section, we will illustrate some of the techniques used in serializing objects by looking at a simple case in which an object containing a C++ string object is serialized. Recall that C++ strings are normally implemented using pointers to dynamically allocated array of char.