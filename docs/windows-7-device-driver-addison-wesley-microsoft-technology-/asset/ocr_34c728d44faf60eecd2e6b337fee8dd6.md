notification of the event. The memory for the event is then freed by WMI according to the behavior of IoWMIWriteEvent.

+   6. After the memory for the EVENT_TRACE_HEADER and any driver event data, if any, has been secured, the following information should be set:

+   Set the Size member to the size of (EVENT_TRACE_HEADER) plus the size of any additional driver event data that will be appended on to the end of EVENT_TRACE_HEADER.

+   Set the Flags member to WNODE_FLAG_TRACED_GUID to have the event sent to the logger. If the event is to be sent to WMI event consumers as well, set the WNODE_FLAG_LOG_WNODE. Note, it is not necessary to set WNODE_FLAG_TRACED_GUID if setting WNODE_FLAG_LOG_WNODE. If both are set, WNODE_FLAG_TRACED_GUID takes precedence and the event is not sent to WMI event consumers.

+   Set the Guid or the GuidPtr member. If using GuidPtr, set WNODE_FLAG_USE_GUID_PTR in the Flags member. Optionally, specify a value for TimeStamp. If the driver does not specify a TimeStamp value, the logger fills this in. If the driver does not want the logger to set the time stamp, it should set WNODE_FLAG_USE_TIMESTAMP in the Flags member.

+   Set any of the following EVENT_TRACE_HEADER members that have meaning to the driver—that is, Class.Type, Class.Level, and Class.Version.

+   Finally, cast the EVENT_TRACE_HEADER to a WNODE_HEADER and set the HistoricalContext value of the Wnode to the logger handle that was saved in the preceding step 4.

+   7. Call IoWMIWriteEvent with the pointer to the EVENT_TRACE_HEADER structure.

The driver should continue logging trace events associated with the control GUID until the driver receives notification to disable event logging via an IRP_MN_DISABLE_EVENTS request.