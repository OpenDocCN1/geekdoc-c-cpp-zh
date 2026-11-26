| USA | Invoice | 10319.0 | 74451.0 |
| --- | --- | --- | --- |
| USA | EngineSize | 1.6 | 8.3 |
| USA | Cylinders | 4.0 | 10.0 |
| USA | Horsepower | 103.0 | 500.0 |
| USA | MPG_City | 10.0 | 29.0 |
| USA | MPG_Highway | 12.0 | 37.0 |
| USA | Weight | 2348.0 | 7190.0 |
| USA | Wheelbase | 93.0 | 144.0 |
| USA | Length | 150.0 | 238.0 |

```
>>> RESPONSE
```

This callback is called for each response. In order to retrieve the results from each CASResponse object that is passed in, you simply iterate over it in a for loop. Each iteration over a CASResponse object returns a two-element tuple containing key and value pair of results. You'll notice that there is always an extra response at the end. This response has no results associated with it and indicates the end of the action.

There are occasions when something happens in the server to cause the action to restart. In cases like this, the results that you have already processed may need to be thrown out. When an action sends a restart event, it means that it's going to start over and it will start sending responses from the beginning again. This event is indicated by the updateflags attribute on the response. If the set contained in the updateflags attribute contains a string 'action-restart', you will need to handle it appropriately for your callback scenario.

While using callbacks allows you to handle server responses as they come back, you can still only process the responses from a single session. To get around that limitation, we'll use another method in the next section.

# Handling Responses from Multiple Sessions Simultaneously

The final method of handling responses is similar to the callback scenario except that the invocation of the action and the result processing are decoupled. This allows you to fire off multiple actions (each on a separate session) then process the results in the order that they come back. Here is a diagram of the process using multiple connection objects.