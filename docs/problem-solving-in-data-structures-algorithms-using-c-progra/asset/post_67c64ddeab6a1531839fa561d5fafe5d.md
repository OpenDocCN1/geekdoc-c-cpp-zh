
to destination station and one when it comes back. So in the system, there will be two train ids. Keeping these two separate ids will make the query easier to implement.

- 10. When final charting is done then each seat is swapped for the empty slots and we try to find the request from source station whose destination is also in that slot. The first fit is allotted that seat.
- 11. A load balancer is used to distribute traffic.
- 12. There may be multiple booking servers which ask for a booking token to the master server. Master server allocates a token for that server and reserve it for some time. When all the user information is filled and payment is done then only it allocates real seat depending upon user preference.
- 13. Slave server will handle user request till the end. Final booking request with the user payment and his complete information will go to the master server and the corresponding ticket will be booked.

## Alarm Clock

How would you design an alarm clock?

### Use Case

Alarm clock should have all the functions of clock. Should be able to show time.

- The User can set the alarm time
- The User can reset the alarm.
- The User can set the alarm.

### Constraints

The Granularity of alarm can be 15 min.

### Test Case

- Set the alarm at some time 6:00AM and set it.
- The Alarm should work at 6:00AM
- Stop the alarm, then alarm should stop ringing.

### Design

There can be a clock class, which manages time and show time to the screen.
It has functions getTime() and setTime()
Alarm Clock extends Clock, and have some more function like startAlarm(), stopAlarm(), setAlarmTime(), ring()

![](img/d30fe075b79bcfb1f5ef7440f98517d8_672_0.png)

### Implementation

A timer entry will run for granularity of 15 min. Alternatively, one min depends on customer requirement.

It will check if current time is equal to alarm time. If true and the alarm is on then ring.

If start Alarm is called, it will set alarm on

If stop alarm is called, it will set alarm off.

## Design for Elevator of a building

### Scenarios

A typical lift has buttons (Elevator buttons) inside the cabin to let the user who got the lift to select his/her desired floor. Similarly, each floor has buttons (Floor buttons) to call the lift to go floors above and a floor below respectively. The buttons illuminate indicating the request is accepted. In addition, the button stops illuminating when the lift reaches the requested floor.

Use cases:

### User

- Presses the floor button to call the lift
- Presses the elevator button to move to the desired floor

### Floor Button & Elevator Button

- Illuminates when pressed by user
- Places an elevator request when pressed

### Elevator

- Moves up/down as per instruction
- Opens/closes the door

### Design

Each button press results in an elevator request which has to be served. Each of these requests is tracked at a centralized place. Elevator Requests, the class that stores, elevator requests can use different algo to schedule the elevator requests. The elevator is managed by a controller class, which we call Elevator Controller. Elevator controller class provide instructions to the elevator. Elevator controller reads the next elevator request to be processed and served.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_674_0.png)

The button is an abstract class defining common behaviour like illuminate, doNotIlluminate. FloorButton, Elevator Button extends Button type and define placeRequest() method which is invoked when a button is pressed. When a floor button or elevator button is pressed a request is added to a common queue.
ElevatorController reads the next request and instruct next action to the elevator.

### How can we extend this to multiple elevators?

In the single elevator scenario, there is a single elevator and an elevator controller and a common server where the floor requests and the elevator button request are stored. Which are processed as per the scheduling algorithm.

To extend this to multiple elevator scenarios there will still be single elevator controller. Floor based requests can be served by any elevator whereas elevator button requests will be served only by the elevator to whom the button belongs.

FloorButton's placeRequest() adds a request to the common queue, which is accessed by the elevator controller thereby assigning the request to one of the elevators. ElevatorButton's placeRequest adds a request to the elevator directly as it is supposed to serve it. Elevator controller will be running various algorithms like shortest seek etc. to decide which lift is supposed to handle which request.

## Valet parking system

Design a valet parking system.

### Use Case

The requirements of the valet parking system should be:

- 1. Given a Parking lot having a fixed number of slots
- 2. Where a car can enter the slot if there is a free slot and then it will be given the direction of the free slot.
- 3. When exiting the car has to pay the fees for the duration of the time it uses parking.

### Constraints

- 1. Parking slots come in multiple sizes- small, mid and large
- 2. Three types of vehicles, small, mid, large
- 3. A small vehicle can park in a small, medium, or large spot
- 4. A medium vehicle can park in a medium or large spot
- 5. A large vehicle can park only in a large spot

### Design & Implementation

The parking lot will have the following interface

```
parkingLot{
    Map<int,Space> unreservedMap;
    Map<int,Space> reservedMap;

    reserveSpace(Space)
    {
        // It will find if there is space in the unreserved map
        // If yes, then we will pick that element and
        // put into the reserved map with the current time value.
    }

    unreserveSpace(Space)
    {
        // It will find the entry in reserve map. If value found then
        // we will pick that Element and put into the unreserved map.
        // And return the charge units with the current time value.
    }
}
```

## OO design for a McDonalds shop

Let us start with the description of how the McDonalds shop works.

- 1. In a McDonalds shop, the Customer selects the burger and directly places the order with the cashier.
- 2. In a McDonalds shop, the Customer waits for the order ready notification. Customer upon being notified that the order is ready collects the burger himself.

There are three different actors in our scenario and below is the list of actions they do.

### Customer

- 1. Pays the cash to the cashier and places his order, get a token number and receipt
- 2. Waits for the intimation that order for his token is ready
- 3. Upon intimation/ notification, he collects the burger and enjoys his drink

### Cashier

- 1. Takes an order and payment from the customer
- 2. Upon payment, creates an order and places it into the order queue
- 3. Provide token and receipt to the customer

### Cook

- 1. Gets the next order from the queue
- 2. Prepares the burger
- 3. Places the burger in the completed order queue
- 4. Places a notification that order for token is ready

| Customer |
|---|
| name |
| contact number |
| +giveOrder() |
| +collectOrder() |

| Cook |
|---|
| -prepareOrder(order) |
| +getOrderFromPendingQueue(order) |
| +addOrderToCompleteQueue(order) |

| Cashier |
|---|
| +takeOrder() |

| OrderCompleteQueue |
|---|
| +addOrder(order) |

| OrderPendingQueue |
|---|
| +addOrder(order) |
| +getNextOrder() |

| Order |
|---|
| orderId |
| +addItemToOrder() |

## Object oriented design for a Restaurant

Let us describe how the restaurant works.

- 1. In a restaurant, the waiter takes order from the customer.
- 2. The waiter waits for the order to be ready and once ready serves the dishes to the customer.

These are the different actors in the model and I have listed the different actions against each actor

### Customer

- 1. Selects the dish from the menu and call upon a waiter
- 2. Places the order
- 3. Enjoys his meal once the dish is served on his plate
- 4. Ask for the bill
- 5. Pays for the services

### Waiter

- 1. Responds to the customers call on the tables he is waiting
- 2. Takes the customer's order
- 3. Places the order in the pending order queue
- 4. Waits for the order ready notifications
- 5. Once notification is received, collects the dish and serves the dish to the corresponding customer
- 6. Receives the bill request from customer
- 7. Asks the Cashier to prepare the bill
- 8. Gives the bill to the customer and accepts the payment

### Cashier

- 1. Accepts the prepared bill request from the waiter for the given order details
- 2. Prepares the bills and hands it over to the waiter
- 3. Accepts the cash from the waiter towards the order

### Cook

- 1. Gets the next order from the pending order queue
- 2. Prepares the dish and push the order to finished order queue
