+   Ping Pong Handover

UE moves on the edge of eNBs caused unnecessary handover in a short time as shown in Fig. 5.

![](bbox=[0.24, 0.16, 0.79, 0.29])

Fig. 5. Ping Pong Handover

+   Call Drop

Problems in LTE/LTE-Advance discussed in addition to the above four issues, but in order to ensure quality of service users, LTE-A further explored Call Drop problem. When users active state, from the original service cell base station handover to the target base station, and the user must ensure the successful handover of the connection will not be interrupted in order to enhance the quality of service users. If these four problems caused because of problems users Call Drop, users must re-establish the connection, causing the user equipment and the base station and reduce the burden of additional user experience, lost important information and so on. Therefore, adjusting the triggering time for the same general solution.

# 2.3 Time-to-Trigger

The Time To Trigger (TTT) is a length of time, and when the signal strength of Target eNB is greater than the signal strength of serving eNB plus a Hys value, it will enter the event A3 condition and completed handover after a TTT administrator set, as depicted in Fig. 6 [11].

![](bbox=[0.26, 0.67, 0.76, 0.86])

Fig. 6. Parameters Involved in the Handover-Trigger Decision