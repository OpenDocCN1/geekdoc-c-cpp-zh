![](bbox=[0.23, 0.11, 0.77, 0.49])

# Variables, Arrays, and Functions

| Variable/Property | Description |
|---|---|
| j | Local variable used for iterating through id if it is an array |
| html | Local variable containing the HTML content of id |
| len | Local variable containing the length of html |
| freq | Local variable containing the time between each call to DoTextRipple() ( in milliseconds, such that the ripple will take msecs milliseconds to complete |
| ctrl, ctr2 | Local variables for counting each character in a ripple, and each repeat of the animation respectively |
| iid | Local variable containing the result of calling setInterval() to be used later when calling clearInterval() |
| temp | Local variable that holds the HTML for each step of the animation |
| innerHTML | Property of id containing its HTML |
| innerText | Property of id in non-Firefox browsers containing its text content |
| textContent | Property of id in Firefox browsers containing its text content |
| TR_Flag | Property of id which is true when a ripple is in process on it |