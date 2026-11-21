LVM manager on Gaia OS. Note that on releases R80 and later, the `lvm_manager` tool can only be successfully used when the system has been booted into Maintenance Mode first.

# Solid State Drive (SSD) Considerations

Some newer Check Point appliances have the option of shipping with Solid-State Drives (SSDs) as opposed to “spinning rust” traditional hard drives. The use of an SSD vs. traditional hard drive will have absolutely no effect on the forwarding and inspection performance of the firewall once it has fully booted up, nor will it impact our performance tuning efforts whatsoever. However the use of an SSD in a firewall will provide some other fringe benefits such as:

+   - Boot-up time after a scheduled reboot, upgrade, or crash will be significantly reduced.
+   - The portion of policy installation time dependent on the firewall completing the storage & load of the policy into the Firewall Workers will be significantly reduced.
+   - Because they have no moving parts, SSDs have a much larger Mean Time Between Failures (MTBF) value and should be more reliable.
+   - Relatively speaking, firewalls very rarely write to their hard drives as long as log transfer to the SMS/MDS is operating properly; as such the chance of the SSD “wearing out” from excessive write operations prior to the firewall hardware itself being retired is negligible.
+   - Version upgrades and application of Jumbo HFAs as CPUSE will be significantly faster.

See here for the latest SSD-related updates: sk113053: FAQ - Solid State Drive (SSD) on the 3200, 5000, 15000, 23000 Appliances.