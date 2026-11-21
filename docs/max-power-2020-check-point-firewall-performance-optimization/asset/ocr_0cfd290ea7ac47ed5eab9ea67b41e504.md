# Site-To-Site VPN Optimization: Key Points

+   - R80.10+ firewalls support MultiCore IPSec and Route-based VPNs by default even when used in conjunction with CoreXL.
+   - The 3DES encryption algorithm should be avoided due to performance reasons; use the GCM-capable Advanced Encryption Standard (AES) algorithms instead, particularly if your firewall hardware supports AES-NI.
+   - For best performance utilize Diffie-Hellman groups 19 & 20, and avoid the setting “one tunnel per pair of hosts” for VPN Tunnel Sharing.
+   - Using Permanent Tunnels or Dead Peer Detection (DPD) is strongly recommended.
+   - Intervening sub-1500 MTUs present between firewalls attempting to pass IPsec traffic will severely impair VPN performance, and can be verified with the tracepath command.
+   - SecureXL acceleration of VPN tunnels can be disabled for individual or all VPN peers via the vpn accel command.