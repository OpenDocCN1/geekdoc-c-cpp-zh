This study bases on the 3GPP Release 10 UE History Information. It designs a Handover prediction mechanism improve the service quality by reducing handover failure rate and ping-pong handover rate. We propose advanced historical information, and add some parameters for the handover judgment and using to predict the Target eNB accurately [7].

The rest of this paper is organized as follows. In Section 2, we discuss information about Handover. In Section 3, we show the proposed model of our handover prediction mechanism based on mobility. Section 4 presents the simulation results, we show the superior of our approach and verify the effectiveness of the proposed scheme. Finally, we conclude this paper in Section 5.

# ## 2 Related Works

# ### 2.1 Handover Procedure

The 3GPP LTE-A handover procedure is defined in [6]. In general is divided into four parts as shown in Fig. 1: UE measures the downlink signal strength and sends the measurement report to serving eNB (1), then processing Handover Preparation (2), Handover Execution (3) and Handover Completion (4) [8].

![](bbox=[0.22, 0.43, 0.8, 0.84])

**Fig. 1.** LTE-A Handover Procedure