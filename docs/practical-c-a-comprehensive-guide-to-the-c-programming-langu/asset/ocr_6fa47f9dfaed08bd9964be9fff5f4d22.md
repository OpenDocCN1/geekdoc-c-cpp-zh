```
if (listen(server_fd, 3) < 0) {
    perror("listen");
    exit(EXIT_FAILURE);
}

if ((new_socket = accept(server_fd, (struct sockaddr *)&address, (socklen_t*)&addrlen)) < 0) {
    perror("accept");
    exit(EXIT_FAILURE);
}

int valread;
while ((valread = recv(new_socket, buffer, BUFFER_SIZE, 0)) > 0) {
    buffer[valread] = '\0'; // Ensure null-termination for string processing
    printf("%s\n", buffer);
}

if (valread < 0) {
    perror("recv");
    exit(EXIT_FAILURE);
}

char *large_message = "A really large message that exceeds the buffer size...";
int total_sent = 0;
int length = strlen(large_message);
while (total_sent < length) {
    int sent = send(new_socket, large_message + total_sent, length - total_sent, 0);
    if (sent < 0) {
        perror("send");
        exit(EXIT_FAILURE);
    }
    total_sent += sent;
}

printf("Large message sent\n");
return 0;
}
```