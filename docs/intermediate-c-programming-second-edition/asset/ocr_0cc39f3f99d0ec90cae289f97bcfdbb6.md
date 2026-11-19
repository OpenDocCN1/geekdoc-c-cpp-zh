At this moment, the server is ready. It calls listen and waits for clients' connections. Calling listen is analogous to sitting next to a telephone waiting for its ringing. The second argument (3 in this example) is the length of the waiting queue, meaning the number of clients allowed to wait for connections.

```
listen(descptr, 3);
printf("Server ready\n");
```

The next few lines creates the variables needed to respond to clients' connections.

```
struct sockaddr_in client;
char message[1024];
int client_sock;
int client_size;
client_size = sizeof(struct sockaddr_in);
srand(time(NULL));
bool keeprun = true;
int whichline;
char oneline[256];
```

The server's function runs continuously in the following steps:

+   1. Wait for a client's connection. After the server calls listen (line 45), the server is ready. When a client intends to connect, the accept function (line 58) informs the server. We can think of the accept as a ringing telephone.
+   2. Randomly choose a line in the CSV file (line 61).
+   3. Read this line from the file. Line 62 goes to the beginning of this line; line 63 reads this line from the file.
+   4. Use write to send the first 81 characters to the client (line 64). The write function has three arguments: the socket, an array of data, and the number of bytes to send.
+   5. Use recv to receive the response from the client (line 65). The recv function needs four arguments: The first three arguments are the socket, an array of data, and the length of the data. The fourth argument is a flag. When the flag's value is zero, recv is the same as the read function.
+   6. Compare the response with the correct answer. Lines 67-68 set the end ('\0') of the two character arrays so that we can use strcmp to compare them (line 69). Please remember that online contains both the puzzle and the correct answer. The answer starts at the index of 82 (after 81 characters for the puzzle and a comma).
+   7. Inform the client whether the answer is correct (line 73).

```
while (keeprun)
{
    client_sock = accept(descptr, (struct sockaddr *) &client,
                         (socklen_t*) &client_size);
    if (client_sock < 0) { return EXIT_FAILURE; }
    whichline = rand() % numline;
    fseek(fptr, whichline * width, SEEK_SET);
    fgets(oneline, 164, fptr);
```