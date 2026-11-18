
## 2.2 Handover Failure, Ping-Pong Handover and Call Drop

The handover failure caused by unsuitable parameter is defined in [9-10], and divided into three cases; Too early handover, too late handover and handover to wrong cell. And the ping-pong handover will burden the eNB with unnecessary handover.

- Too Early Handover

Radio link failure caused by a low value of TTT as shown in Fig. 2.

![](img/207b1156b3e1975e9436d1783250becc_1723_0.png)

Fig. 2. Too Early Handover

- Too Late Handover

Radio link failure caused by a high value of TTT as shown in Fig. 3.

![](img/207b1156b3e1975e9436d1783250becc_1723_1.png)

Fig. 3. Too Late Handover

- Handover to Wrong Cell

The signal overlapping when UE is on the edge of eNBs, and UE choice a wrong Target eNB result in radio link failure as shown in Fig. 4.

![](img/207b1156b3e1975e9436d1783250becc_1723_2.png)

Fig. 4. Handover to Wrong Cell

- Ping Pong Handover

UE moves on the edge of eNBs caused unnecessary handover in a short time as shown in Fig. 5.

![](img/207b1156b3e1975e9436d1783250becc_1724_0.png)

Fig. 5. Ping Pong Handover

- Call Drop

Problems in LTE/LTE-Advanced discussed in addition to the above four issues, but in order to ensure quality of service users, LTE-A further explored Call Drop problem. When users active state, from the original service cell base station handover to the target base station, and the user must ensure the successful handover of the connection will not be interrupted in order to enhance the quality of service users. If these four problems caused because of problems users Call Drop, users must re-establish the connection, causing the user equipment and the base station and reduce the burden of additional user experience, lost important information and so on. Therefore, adjusting the triggering time for the same general solution.

## 2.3 Time-to-Trigger

The Time To Trigger (TTT) is a length of time, and when the signal strength of Target eNB is greater than the signal strength of serving eNB plus a Hys value, it will enter the event A3 condition and completed handover after a TTT administrator set, as depicted in Fig. 6 [11].

![](img/207b1156b3e1975e9436d1783250becc_1724_1.png)

Fig. 6. Parameters Involved in the Handover-Trigger Decision

## 2.4 UE History Information

Collect information about the UE for as long as the UE stays in one of its cells, and store the collected information to be used for future handover preparation as shown in Table 1 [12].

**Table 1. UE History Information**

| Me/Group Name | Presence | Range | IE Type and Reference | Semantics Description | Criticality | Assigned Criticality |
|---|---|---|---|---|---|---|
| Last Visited Cell ID | M | 1 to MaxNumCells | | Cell ID of the Last Visited Cell | | |
| Last Visited Cell | M | | 9.2.4 | | | |

At handover preparation, add the stored information to the Last Visited Cell and include the UE History Information in the HANDOVER REQUEST message, and the Last Visited Cell information as shown in Table 2.

**Table 2. Last Visited Cell Information**

| Me/Group Name | Presence | Range | IE Type and Reference | Semantics Description | Criticality | Assigned Criticality |
|---|---|---|---|---|---|---|
| Global Cell ID | M | | 9.2.4 | | | |
| Cell Type | M | | ENUMERATED (macro cell, micro cell, ...) | | | |
| Time UE stayed in cell | O | | INTEGER (0...600...) | in seconds | | |

In the long-term evolution technology, because of too much femtocell can cause unnecessary handover and ping-pong handover. It may occur to reduce system capacity could even lead to breaking news, so Nurul'AinAmiruddin other scholars proposed a moving historical information provided by the device according to the user, Markov practiced forecast to reach mobile device users to move the track to reduce handover times and improve handover performance. In order to facilitate the subsequent chapters illustrate, we referred to this mechanism Mobility Prediction via Markov Chains (PMPC) [13].

## 3 A Handover Prediction Mechanism Based on Mobility

This chapter presents the Handover Prediction Mechanism which aims to reduce the handover failure rate and ping-pong handover rate. Flow chart as the proposed scheme is shown in Fig. 7.

### 3.1 System Model

In this research, we join six parameters into history information as follows.

- Connected Frequency: Recorded the number of UE connect base station.
- Reconnected Time: Recorded time of handover failure.
- Connected Cell Time: Purpose of calculating the rate of movement of UE.

![](img/207b1156b3e1975e9436d1783250becc_1726_0.png)

Fig. 7. The Flow Chart of the improved handover mechanism

- Leaving Cell Time: Purpose of calculating the rate of movement of UE.
- User Velocity: In order to adjust Time-to-Trigger.
- Time-to-Trigger: This parameter is recorded to deal with the handover failure caused by too early, too late handover or handover to wrong cell.

All the parameters will update when Handover is finished by Source eNB. The recording of the parameters will base on the threshold and detected handover failure type. And the history information record as shown in Fig. 8.

![](img/207b1156b3e1975e9436d1783250becc_1727_0.png)

Fig. 8. History Information records

### 3.2 Proposed Mechanism

This section presents how we maintain the history information record, and the steps of mechanism. The flow chart of the prediction mechanism as shown in Fig. 9, if the standard can't be chosen by RSRP/RSRQ, the decision will be made according to the parameters we proposed.

First, confirming whether the cell has been connected to know whether UE in constant connection. If the cell hasn't been connected, it will increase the number of connection.

Second, determining whether the cell has reconnected time recorded. If there is record, it will ignore this cell, using traditional methods of handover decisions and update parameters. The purpose of this judgment to ensure avoiding handover to wrong cell again.

Third, it will be into mobility robustness optimization. Then it will detect if the handover failure happened, and processing according to the failure type. Increasing TTT value when too early handover, decreasing TTT value when too late handover and recording the Reconnect Time when handover to wrong cell happened.

Fourth, in order to more accurate Time-to-Trigger value is set. Then UE will be calculated velocity. Increasing TTT value when velocity too fast, decreasing TTT value when velocity too slow.

Finally, we will update the history information presented in the action section 3.3, and the UE handover action. After several updates, the trigger time will be adjusted to meet this UE to facilitate the handover reference value.

![](img/207b1156b3e1975e9436d1783250becc_1728_0.png)

Fig. 9. The flow chart of the Proposed Mechanism

### 3.3 Update History Information

The update of history information follows parameters as shown in Fig. 10. First, confirm that the information is more than 16 items, if the number does not exceed 16 items, it will add the newest information into the history information, if more than 16 items, it will delete the oldest historical information and add the new information into the history information to facilitate the user to determine the next handover. Final UE will handover to the target cell.

![](img/207b1156b3e1975e9436d1783250becc_1729_0.png)

Fig. 10. The update of history information record

## 4 Simulation Results

### 4.1 Simulation Environment

We use a system level simulation of LTE networks based on Matlab [9]. Compared with standard method with Time UE stayed information. The other simulation parameters are summarized in Table 3 [13].

**Table 3. Simulation parameters**

| Parameter | Value |
| :--- | :--- |
| eNB layout | 19 sites |
| Number of UE | 38 |
| Distance between eNBs | 100 meter |
| eNB Transmission power | 46 dBm |
| Shadowing standard deviation | 8 dB |
| Initial Time-to-Trigger | 320 ms |
| UE speed | 3, 50, 120 km/hr |
| Mobility Model | random direction |
| Handover margin | 5 dB |
