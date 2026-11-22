```
} else if (strcmp(method, "POST") == 0) {
    // Handle POST request
    if (strcmp(uri, "/") == 0) {
        char *response = "HTTP/1.1 200 OK\nContent-Type: text/plain\n\nHello, POST!";
        send(client_fd, response, strlen(response), 0);
    } else {
        char *response = "HTTP/1.1 404 Not Found\n";
        send(client_fd, response, strlen(response), 0);
    }
} else if (strcmp(method, "PUT") == 0) {
    // Handle PUT request
    if (strcmp(uri, "/") == 0) {
        char *response = "HTTP/1.1 200 OK\nContent-Type: text/plain\n\nHello, PUT!";
        send(client_fd, response, strlen(response), 0);
    } else {
        char *response = "HTTP/1.1 404 Not Found\n";
        send(client_fd, response, strlen(response), 0);
    }
} else if (strcmp(method, "DELETE") == 0) {
    // Handle DELETE request
    if (strcmp(uri, "/") == 0) {
        char *response = "HTTP/1.1 200 OK\nContent-Type: text/plain\n\nHello, DELETE!";
        send(client_fd, response, strlen(response), 0);
    } else {
        char *response = "HTTP/1.1 404 Not Found\n";
        send(client_fd, response, strlen(response), 0);
    }
} else {
    printf("Unknown HTTP method: %s\n", method);
    char *response = "HTTP/1.1 400 Bad Request\n";
    send(client_fd, response, strlen(response), 0);
}
```

In this code, for each HTTP method, we check if the URI is the root ("/"). If it is, we send a 200 OK response with a simple greeting. If the URI is not