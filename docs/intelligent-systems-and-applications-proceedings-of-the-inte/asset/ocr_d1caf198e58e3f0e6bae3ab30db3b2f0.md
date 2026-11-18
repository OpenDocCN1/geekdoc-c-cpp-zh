![](bbox=[0.1, 0.08, 0.88, 0.43])

Fig. 2. Information collecting phase of the proposed protocol

# 3.3 Verification Phase

In this phase, the reader gathers all the information from the certain tag group. The BPS analyzes the received information after checking the validity of the tags. We would like to emphasize two different kinds of verifying methods are provided considering of various situations. One of the authenticating ways is to check the combination of the gathered random numbers, which is suitable in fast-scanning situation. Another way is to check validity of the gathered C_i. This way suits for meticulous scanning and takes more time. The detailed steps of this phase are as follows:

+   - The reader R_i sends (r_i, C_i, r_GX, U_i) of the different tags to the BPS one by one.
+   - After gathering all the information, the BPS computes ID_i, U_i @ GID_n @ r_i in the purpose of acquiring the identifiers of the tags.
+   - The BPS is designed to have two different modes in the final verification of the RFID tags. In mode 1, the BPS verifies the random numbers to judge the validity of the tags, which is suitable in fast scanning situation.
+   - In mode 2, the BPS verifies the received C_i, which is suitable in complex authentication. The brief description of this phase is shown in Fig. 3.