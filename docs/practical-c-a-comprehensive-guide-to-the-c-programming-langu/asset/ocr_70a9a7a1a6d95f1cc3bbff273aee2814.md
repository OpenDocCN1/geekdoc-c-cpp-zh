# # 3.9.4 MONGODB DATABASE

In this chapter, we will explore how to connect to a MongoDB database using the C programming language. MongoDB is a source-available cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with optional schemas.

# ## Setting Up MongoDB C Driver

Before we can start writing code, we need to install the MongoDB C Driver. This can typically be done through your system's package manager. For example, on a Debian-based system like Ubuntu, you can use the following command:

bash:

```
sudo apt-get install libmongoc-1.0-0
```

# ## Establishing a Connection

Once the library is installed, we can start writing our C program. The first step is to include the necessary header file and establish a connection to the MongoDB server:

C:

```
#include <bson/bson.h>
#include <mongoc/mongoc.h>
#include <stdio.h>

int main() {
    mongoc_client_t *client;
```