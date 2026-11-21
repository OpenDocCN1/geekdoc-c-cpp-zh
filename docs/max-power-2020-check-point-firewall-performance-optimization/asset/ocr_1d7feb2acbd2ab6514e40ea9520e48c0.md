the cipher_util tool see sk126613: Cipher configuration tool for R80.x Gateways.

+   3. If your firewall does NOT support AES-NI, use the cipher_util tool to prefer the standard AES cipher suites first, followed by GCM-capable AES cipher suites, followed by RC4 and 3DES ones (if enabled at all). These cipher changes can be made “on the fly” without the need to reboot the firewall.

+   4. Make sure there is adequate idle time available on the Firewall Worker instances during the firewall’s busiest period. For every Firewall Worker instance configured one wstlsd process is spawned, which handles the initial HTTPS negotiation for all inspected HTTPS connections on the same core as that particular Firewall Worker instance. If all the cores assigned to Firewall Workers instances are consistently running at more than 85% utilization, the wstlsd processes will probably be starved for CPU. As a result, sites subject to HTTPS Inspection will suffer slow initial page loads.

+   5. If attempting to perform benchmarking of HTTPS Inspection on a Check Point firewall, be sure to enable HTTPS Inspection in “Test Mode” as detailed here: sk104717: HTTPS Inspection Enhancements in R77.30 and above. HTTPS Inspection Test Mode compensates for non-uniqueness quirks in HTTPS load-testing traffic, and helps ensure accurate performance results.

+   6. If attempting a kernel debug of traffic subject to HTTPS Inspection due to performance problems, the actual decrypted data will not be shown in the debug results which can hinder troubleshooting efforts. To make the decrypted data appear in the kernel debug itself execute the following commands:

```
fw ctl set int https_inspection_show_decrypted_data_in_debug 1
fw ctl set int ssl_inspection_extra_debug 1
```

If you use these settings for illegal and/or immoral purposes, you are a very bad person and should be ashamed of yourself.