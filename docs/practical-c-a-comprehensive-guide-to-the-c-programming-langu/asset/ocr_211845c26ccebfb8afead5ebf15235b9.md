```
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

# Retrieving Results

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