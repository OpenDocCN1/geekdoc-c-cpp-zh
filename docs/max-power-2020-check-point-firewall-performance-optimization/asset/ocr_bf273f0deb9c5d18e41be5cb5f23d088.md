required. For the latest information about the Priority Queues feature consult: sk105762: Firewall Priority Queues in R77.30 / R80.10 and above.

If USFW is enabled, Priority Queues are supported but only in static priority mode; real-time load cannot be used for priority classification. What this means is that while it is possible to create static queuing rules that force elephant flows/heavy connections to the last in line for processing on a Firewall Worker instance, you must know ahead of time the attributes of the elephant flow(s) to set that up. Live, real-time connection and CPU load information cannot be used in making a dynamic Priority Queuing adjustment if USFW is enabled. For instructions about how to set up static Priority Queue treatment of elephant flows with known attributes via the $FWDIR/conf/prioq.conf configuration file, see section 4 of sk105762: Firewall Priority Queues in R77.30 / R80.10 and above.

If Priority Queues are enabled and becomes active due to CPU saturation in a Firewall Worker instance, it can increase the chances of packet loss due to an overflow of the CoreXL input queue on the saturated worker as described here: sk61143: Traffic is dropped by CoreXL with "fwmultik inbound packet_from_dispatcher Reason: Instance is currently fully utilized". If this specific situation is encountered, I'd recommend using the other elephant flow mitigation strategies described in this chapter first to ameliorate this problem. Just like interface ring buffers, increasing the CoreXL input queue buffer should be considered a last resort, as it is only obscuring a symptom of the problem and not solving the actual problem itself.

One last note: the Priority Queues feature may not operate as expected on a 2-core firewall and should be left disabled.

# Forcing Acceleration of Elephant Flows with fast_accel

![](bbox=[0.06, 0.75, 0.16, 0.81])

While using the fast_accel feature ensures highly efficient handling of the elephant flow traffic in the SXL path, doing so disables almost all firewall inspection of that traffic, regardless of what your Access Control and Threat Prevention policies