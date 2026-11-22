# FIGURE 13.13 The first iteration of the statechart for the Elevator Subcontroller Class.

Elevator Subcontroller Event Loop

Checking if Elevator Button is Turned On 1
Send message to elevator button

Waiting for Sensor Message
sensor message received

Going Into Wait State
Close elevator doors
elevator doors closed
after timeout

Determining if Stop Requested
Send message to scheduler that elevator is nearing floor f

Processing Next Request
Send message to elevator
doors to close after
timeout
Send message to elevator
to open doors in
direction d
Wait for sensor message

Processing New Request
Send message to elevator button
to turn itself off
Send message to scheduler that
a new request has been made

Continuing Moving
Send message to
elevator to move one
more floor one
further in direction d

Checking if Elevator Button is Turned On 2
Send message to elevator button
elevator button
turned off
elevator button
turned on

Processing Existing Request
Send message to elevator
button to turn itself off

Updating Requests, Buttons
Send message to floor
subcontroller that elevator
has left floor moving in
direction d

Stopping At Floor
Send message to doors to open
Start timer