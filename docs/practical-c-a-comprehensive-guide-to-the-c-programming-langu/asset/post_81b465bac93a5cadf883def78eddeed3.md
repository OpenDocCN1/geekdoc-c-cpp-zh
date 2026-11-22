
BSON_APPEND_OID (doc, "_id", &oid);
BSON_APPEND_UTF8 (doc, "hello", "world");

if (mongoc_collection_insert_one (collection, doc, NULL, NULL, &error)) {
  fprintf (stderr, "%s\n", error.message);
}

In this code, we're creating a new BSON document and inserting it into the collection. If the query fails for any reason, we print an error message.

## Retrieving Results

After executing a `SELECT` query, we can retrieve the results using the `mongoc_collection_find_with_opts` function:

C:

```
bson_t *query;
mongoc_cursor_t *cursor;
const bson_t *doc;
char *str;

query = bson_new ();
cursor = mongoc_collection_find_with_opts (collection, query, NULL, NULL);

while (mongoc_cursor_next (cursor, &doc)) {
  str = bson_as_json (doc, NULL);
  fprintf (stdout, "%s\n", str);
  bson_free (str);
}

bson_destroy (query);
mongoc_cursor_destroy (cursor);
```

In this code, we're executing a SELECT query to retrieve all documents from the collection. We then iterate over the results and print each document.

## Closing the Connection

Finally, after we're done with the database operations, we close the connection using the `mongoc_cleanup` function:

C:

```
mongoc_cleanup();
```

This is a basic overview of how to connect to a MongoDB database using C and the MongoDB C Driver. There's a lot more you can do, including handling BSON data, error handling, and more.

However, this should give you a good starting point for working with MongoDB databases in your C programs. Always remember to check the return values of the functions and handle any errors that might occur.

## 3.9.5 CASSANDRA DATABASE

In this chapter, we will explore how to connect to a Cassandra database using the C programming language. Cassandra is a highly scalable, high-performance distributed database designed to handle large amounts of data across many commodity servers, providing high availability with no single point of failure.

### Setting Up DataStax C/C++ Driver for Apache Cassandra

Before we can start writing code, we need to install the DataStax C/C++ Driver for Apache Cassandra. This can typically be done by building the driver from source like in the following example:

bash:

```
# Install required packages
sudo apt-get install git cmake build-essential libuv1-dev libssl-dev

# Clone the DataStax C/C++ driver for Apache Cassandra
git clone https://github.com/datastax/cpp-driver.git

# Enter the repository directory
cd cpp-driver

# Create and enter the build directory
mkdir build
cd build

# Build the driver
cmake ..
make

# Install the driver
sudo make install
```

More advanced instructions for building and installing the driver can be found in the official DataStax documentation.

### Establishing a Connection

Once the driver is installed, we can start writing our C program. The first step is to include the necessary header files and establish a connection to the Cassandra cluster:

C:

```
#include <cassandra.h>
#include <stdio.h>

int main() {
    /* Setup and connect to cluster */
    CassFuture* connect_future = NULL;
    CassCluster* cluster = cass_cluster_new();
    CassSession* session = cass_session_new();

    /* Add contact points */
    cass_cluster_set_contact_points(cluster, "127.0.0.1");

    /* Provide the cluster object as configuration to connect the session */
    connect_future = cass_session_connect(session, cluster);

    /* This operation will block until the result is ready */
    CassError rc = cass_future_error_code(connect_future);

    printf("Connect result: %s\\n", cass_error_desc(rc));

    /* Handle connection error */
    if (rc != CASS_OK) {
        /* Handle error */
    }
const char* message;
size_t message_length;
cass_future_error_message(connect_future, &message, &message_length);
fprintf(stderr, "Unable to connect: '%.*s'\n", (int)message_length, message);
}

/* ... (execute queries and retrieve results) */

/* Close the session */
cass_future_free(connect_future);
cass_cluster_free(cluster);
cass_session_free(session);

return 0;
}
```

In this code, we first create a new cluster object and set the contact points. The contact points are used to initialize the driver and discover the rest of the nodes in the cluster. We then connect the session to the cluster.

### Executing Queries

Once a connection is established, we can execute CQL (Cassandra Query Language) queries using the `cass_session_execute` function:

```
CassStatement* statement = cass_statement_new("SELECT * FROM keyspace1.table1", 0);

CassFuture* query_future = cass_session_execute(session, statement);

/* Statement objects can be freed immediately after being executed */
cass_statement_free(statement);

/* This will block until the query has finished */
CassError rc = cass_future_error_code(query_future);

printf("Query result: %s\n", cass_error_desc(rc));

if (rc != CASS_OK) {
  /* Handle error */
  const char* message;
  size_t message_length;
  cass_future_error_message(query_future, &message, &message_length);
  fprintf(stderr, "Unable to run query: %.*s\n", (int)message_length, message);
}

/* The future can be freed immediately after getting the result object */
cass_future_free(query_future);
```

In this code, we're executing a SELECT query to retrieve all rows from a table. If the query fails for any reason, we print an error message.

### Retrieving Results

After executing a SELECT query, we can retrieve the results using the `cass_iterator_from_result` function:

C:

```
const CassResult* result = cass_future_get_result(query_future);
CassIterator* iterator = cass_iterator_from_result(result);

while (cass_iterator_next(iterator)) {
  const CassRow* row = cass_iterator_get_row(iterator);
  const CassValue* value = cass_row_get_column_by_name(row, "column1");

  /* Handle the value retrieved from the column... */
}

cass_result_free(result);
cass_iterator_free(iterator);
```

In this code, we're executing a SELECT query to retrieve all rows from a table. We then create an iterator from the result and iterate over the rows.

For each row, we retrieve a value by column name.

### Closing the Connection

Finally, after we're done with the database operations, we close the connection:

C:

```
CassFuture* close_future = cass_session_close(session);
cass_future_wait(close_future);
cass_future_free(close_future);
```

This is a basic overview of how to connect to a Cassandra database using C and the DataStax C/C++ Driver for Apache Cassandra. There's a lot more you can do, including prepared statements, error handling, and more. However, this should give you a good starting point for working with Cassandra databases in your C programs. Always remember to check the return values of the functions and handle any errors that might occur.

## 3.10 FILE PROCESSING (I/O OPERATIONS)

In the realm of programming, one of the most common tasks is file processing. Whether it's reading data from files, writing results to files, or manipulating file content, file processing is a crucial skill for any programmer. In this chapter, we will delve into the various file processing techniques in the C language, focusing on XML, JSON, CSV, and ZIP files.

Each of these file formats serves a unique purpose and has its own set of benefits. XML and JSON, for instance, are widely used for storing and exchanging data due to their readability and support for hierarchical structures. CSV files, on the other hand, are a popular choice for storing tabular data because of their simplicity and compatibility with spreadsheet programs. ZIP files are used for compressing and archiving files, making them an essential format for managing file storage and transfers.

In the context of the C language, there are numerous libraries available that provide robust and efficient ways to handle these file formats. These libraries abstract the complexities of file processing, allowing you to read, write, and manipulate files with relative ease.

Throughout this chapter, we will provide a comprehensive overview of these file processing methods. We will start by covering the basics of each file format, followed by a detailed explanation of how they can be manipulated using C. We will also provide code examples to illustrate these concepts, giving you a practical understanding of how to implement these techniques in your own programs.

Whether you're a beginner just starting out with C, or an experienced programmer looking to expand your skill set, this chapter will equip you with the knowledge and skills to handle a wide range of file processing tasks in C. So, let's get started and dive into the fascinating world of file processing.
