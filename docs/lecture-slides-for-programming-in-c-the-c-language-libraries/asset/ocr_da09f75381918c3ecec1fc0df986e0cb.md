+   - most frequently used events are often those related to cache behavior

+   - instructions per cycle could be computed from events:
+     - PAPI_TOT_CYC and PAPI_TOT_INS

+   - L1 cache data miss rate could be computed from events:
+     - PAPI_L1_DCM and PAPI_L1_DCA; or
+     - PAPI_L1_DCM and PAPI_L1_DCH; or
+     - PAPI_L1_DCM, PAPI_LD_INS, and PAPI_SR_INS

+   - L2 cache (total) miss rate could be computed from events:
+     - PAPI_L2_TCM and PAPI_L2_TCA; or
+     - PAPI_L2_TCM and PAPI_L2_TCH; or
+     - PAPI_L2_TCM, PAPI_LD_INS, and PAPI_SR_INS