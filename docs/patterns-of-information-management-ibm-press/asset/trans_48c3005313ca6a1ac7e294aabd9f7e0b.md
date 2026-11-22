

Synchronizing between the information collections can be done using MIRRORING PROVISIONING if synchronizing from a master to a reference, or between reference copies, and using PEER PROVISIONING if between masters.

## 信息活动

### 上下文

The way an information element is managed depends on what it represents and how it is used.

### 问题

An organization needs to keep track of its activities to ensure it keeps its promises to deliver value and receives appropriate recognition.

This information is sometimes referred to as the transaction record of the activity and is used to record the decisions and actions of the information processes that are supporting the activity. Once the activity is complete, the organization may need to understand why a decision was made—or why an activity resulted in a particular outcome. Typically, this analysis happens some time after the event and the values of related information assets may have changed since the work was carried out.

### 示例

MCHS Trading must keep track of the orders it has accepted to make sure it delivers the goods as promised and collects appropriate payment. Once the order is shipped, MCHS Trading needs to know the actual name and address of the customer that was associated with a particular order in case there is an issue with the delivery. This is particularly important when a customer changes his or her address—was the order associated with the old address or the new one?

### 作用力

- Activity is distributed—Not all of the activity to fulfill a business commitment occurs at the same time, place, or through a single information process.
- Intermittent failures occur—One or more information nodes may fail while an activity is partially complete. The information supply chain needs to recover and continue with the activity.
- Historical information is required—Not all information nodes are able to support temporal queries and so this historical information must be stored away from the originating information collection.

### 解决方案

Create a record of each activity with information about the environment in which the activity took place.

An information activity is a stored record of a business activity. While the activity is in progress, one or more information processes that are supporting the business activity maintain it. The information held within an information activity typically includes the following:

- Links to the information assets that are involved in the activity
- Links to the information events that are relevant to the activity
- Details of the steps that have been processed so far and the current state of the activity

The information activity is typically persisted as an information entry in an information collection. When the information process is complete, the information activity is marked as complete and this final update is persisted to the information collection. The information activity is not updated again. It may be retrieved at a later time to understand how the activity was processed.

When the information activity is no longer needed for reference, it can be either deleted or archived to free up operational storage.

### 后果

### 益处：

- The information activity pattern provides an elegant solution for storing the values associated with an information process along with its current state.

### 负面影响：

- When an information process spans multiple information nodes, the out-of-date information activities are left on the information nodes that have completed their processing. Knowledge of the structure of the information process is needed to chase down the most up-to-date copy of the information activity.
- At some point in time after the information process instance has completed, the information supply chain must either archive or delete the information activity because the number of information activities grows over time.
- Storing the information activities once the information process is complete results in lot of additional information being kept for the rare occasion when it is necessary to investigate the processing or a particular piece of work. So the ability to understand a complete picture in these circumstances needs to be weighed against the increase in information being stored.

### 示例已解决

When one of the MCHS Trading order-taking applications—E-Shop, Mail-Shop, or Stores—takes an order, it creates an information activity to represent the order.

Order information stored by MCHS Trading's applications always includes details of the customer's name, address, and customer number. It also includes the date and time the order was taken and the channel used. This means that there is a permanent record of where the goods were sent, even if the customer changes address at a later date.

This order information is sent to the Shipping application, which packages up the ordered goods and sends them to the customer. The order information is updated with the package information and the date it was sent. Then the order information activity is sent to the Invoicing application, where an invoice is sent and the payment is received. Again, the Invoicing application records the progress of collecting the payment in the order information activity.

When the order information activity is passed to the Shipping application, the order-taking applications do not update their copy of the activity again. Similarly, when the Shipping application sends the order information activity to the Invoicing application, it no longer updates its copy. The result is that you have to query the right application to find the latest state of the order, and there are three copies of the order information activity to delete/archive when they are no longer needed.

### 已知用途

An information process will use an information activity to store information about the business transaction it is processing.

In data warehousing applications, information activities are sometimes called transaction records, which are stored in fact tables in the data warehouse. These information activities may be consolidated from the various operational systems running the organization's business.

### 相关模式

An information activity typically describes the status of one or more instances of an INFORMATION PROCESS. It is fed from the INFORMATION PROCESSING VARIABLES of these information processes.

Information activities can be centrally stored and maintained in an INFORMATION ACTIVITY HUB.

When DAISY CHAIN PROVISIONING is being used, a copy of the information activity is put into an INFORMATION PAYLOAD, which is sent between the supporting INFORMATION NODES using an INFORMATION FLOW or an INFORMATION REQUEST.

## 信息事件

### 上下文

The way an information element is managed depends on what it represents and how it is used.

### 问题

*Something significant has occurred and the organization needs to react to it.*

Such an event can have consequences, either immediately, or sometime later.

### 示例

An MCHS Trading customer phones the customer support center to notify the organization that he has changed his address.

### 作用力

- Auditors require proof—It is not enough for an organization to comply with a regulation—they need to be able to demonstrate that they are compliant.
- Events happen in many places—It is necessary to capture the event type, time, location, and context in which it occurred.
- Events happen in awkward places—The information process or individual who detects a significant event may not be the place where it can be processed.

### 解决方案

*Record the event and send it to the parties who must react to the new situation.*

The record of an event is called an information event. The type of information in an information event information element includes the following:

- The type of event
- The date/time it occurred
- Who or what detected it
- The information process that was executing, plus some of its context
- Links to other related information elements
- Other relevant information values

The life cycle of an event is simple. The record of the event is created and stored. It may be retrieved, read, and copied to different locations. However, the content should never be changed from the time it is created to the time it is deleted. This means it is a true record of the event as it was detected at a particular moment in time. When the event is processed, it is linked to the information activity relevant to this processing.

