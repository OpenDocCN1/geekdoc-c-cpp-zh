```
void send_command(int id, char *name, char *command_string) {
    char *message, *header;
    if (id == KEY_TRUM) (
        message = rallloc(sizeof(int) + HEADER_LEN + ...
        ...
    } else {
        ...
    }
    sprintff(message, "%s%s%s", header, command_string, footer);
    mart_key_send(message);
    free(message);
}
```

But how would we write a test for a function like that? Especially because the only way to find out what happens is to be right where the call to mart_key_send is? What if we took a slightly different approach.

We could test all of that logic before the mart_key_send call if it was in another function. We might write our first test like this:

```
char *command = form_command(1,
    "Mike Ratledge",
    "56.78:cusp:-78");
assert(strcmp("<-rsp-Mike Ratledge<36:78:cusp:-72b-<rsp>",
    command));
```

Then we can write a form_command function, which returns a command:

```
char *form_command(int id, char *name, char *command_string) {
    char *message, *header;
    if (id == KEY_TRUM) (
        message = rallloc(sizeof(int) + HEADER_LEN + ...
        ...
    } else {
        ...
    }
    sprintff(message, "%s%s%s", header, command_string, footer);
    mart_key_send(message);
    return message;
}
```

When we have that, we can write the simple send_command function that we need:

```
void send_command(int id, char *name, char *command_string) {
    char *command = form_command(id, name, command_string);
    mart_key_send(command);
}
free(message);
}
```