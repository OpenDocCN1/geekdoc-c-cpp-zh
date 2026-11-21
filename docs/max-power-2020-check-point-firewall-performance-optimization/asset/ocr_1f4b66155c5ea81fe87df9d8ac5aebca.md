Open hardware firewall processors that support AES-NI can also take advantage of AES acceleration as well; most server-class processing architectures manufactured after 2011 include support for AES-NI. However some vendors disable AES-NI support by default in the server's BIOS (consult your open hardware vendor's documentation if this is the case). Making the conversion for all tunnels from 3DES to AES, and combined with AES-NI hardware support, can yield truly amazing VPN performance improvements.

While there is no direct way to determine if AES-NI is currently being utilized by the firewall, it is possible to see if AES-NI was detected when the firewall was booted. Run the command `dmesg | grep AES`.

If AES-NI support is present you will see the following:

```
VPN-1: AES-NI is allowed on this machine. Testing hardware support.
VPN-1: AES-NI is supported on this hardware
```

If AES-NI support is not available you will see this:

```
VPN-1: AES-NI is not supported on this hardware.
```

For AES-NI capability testing to execute, and the above messages to be generated at all, the IPsec VPN blade must already be enabled on the firewall. Verifying AES-NI is active (if supported) will at minimum quadruple AES encryption/decryption speed, so if supported and active it is well worth your while to convert existing VPN tunnels away from 3DES and towards AES. Check Point has a great write-up on the relative performance levels of different encryption and hashing algorithms: see sk73980: Relative speeds of algorithms for IPsec and SSL. In addition, this SK extols the virtues of using AES over 3DES for improved performance: sk89850: Slow traffic speed (high latency) when transferring files over VPN tunnel with 3DES encryption.

# IPsec VPN Algorithms & SecureXL

While offloading of eligible IPsec VPN traffic into the Accelerated Path can improve overall VPN performance, the SHA-384 hashing algorithm is still not implemented in SecureXL and will preclude SecureXL acceleration of all IPsec VPN traffic utilizing it.