![](bbox=[0.19, 0.08, 0.8, 0.32])

Fig. 8. History Information records

# 3.2 Proposed Mechanism

This section presents how we maintain the history information record, and the steps of mechanism. The flow chart of the prediction mechanism as shown in Fig. 9, if the standard can't be chosen by RSRP/RSRQ, the decision will be made according to the parameters we proposed.

First, confirming whether the cell has been connected to know whether UE in constant connection. If the cell hasn't been connected, it will increase the number of connection.

Second, determining whether the cell has reconnected time recorded. If there is record, it will ignore this cell, using traditional methods of handover decisions and update parameters. The purpose of this judgment to ensure avoiding handover to wrong cell again.

Third, it will be into mobility robustness optimization. Then it will detect if the handover failure happened, and processing according to the failure type. Increasing TTT value when too early handover, decreasing TTT value when too late handover and recording the Reconnect Time when handover to wrong cell happened.

Fourth, in order to more accurate Time-to-Trigger value is set. Then UE will be calculated velocity. Increasing TTT value when velocity too fast, decreasing TTT value when velocity too slow.

Finally, we will update the history information presented in the action section 3.3, and the UE handover action. After several updates, the trigger time will be adjusted to meet this UE to facilitate the handover reference value.