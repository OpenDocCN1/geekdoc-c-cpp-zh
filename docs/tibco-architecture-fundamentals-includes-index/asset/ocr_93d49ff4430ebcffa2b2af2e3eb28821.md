certain activities could be performed simultaneously to minimize latency in the process. On the other hand, a sequential execution of the activities shown earlier is also perfectly acceptable.

# ATM Withdraw Cash Process-Pattern Mapping

The mapping of the withdrawal cash process onto the ATM architecture pattern is shown in Figure 3-11. As in the earlier example, some of the activities become distributed across multiple participants. In this particular case, the distribution itself introduces some exception scenarios that require some refinement of the process. One particular scenario of concern is when there might be a delay between the verification of funds availability and the reporting of the funds distribution. The problem to be avoided here is one of the funds still appearing to be available in the bank system and being withdrawn (via some unspecified mechanism) before the account balance can be updated.

The solution to this problem is a refinement of the “verify funds availability” activity into one that obtains a disbursal authorization. This disbursal authorization places a hold on the funds in the account

| Customer | ATM Machine | ATM Server | Bank System |
| :--- | :--- | :--- | :--- |
| Insert card and enter PIN | display transaction choices | | |
| select withdraw cash | prompt for amount | | |
| enter amount | submit request for disbursal authorization | determine bank and forward request | Identify customers, identify account, authorize disbursal |
| | | forward response | |
| remove cash | dispense cash | | |
| | report funds disbursed | forward report | update account balance |
| remove card and receipt | print receipt and return atm card | forward acknowledgement | |

Figure 3-11: Withdraw Cash Process-Pattern Mapping