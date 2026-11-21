# QOS inbound & outbound pkts/Total pkts

These two paths implement the Quality of Service (QoS) blade and were known as the QXL path in R80.10 and earlier. Unless the QoS blade is enabled on the firewall, these counters will always show a value of zero. Note that unlike in R80.10 and earlier, enabling the QoS blade does NOT force all traffic traversing the firewall into the F2F path in R80.20+; QoS can now be enforced directly by SecureXL when inspecting traffic that is fully accelerated in the SXL path. As such QoS can be an effective tool to use in R80.20+ that will not cause significantly increased overhead on the firewall as it did on R80.10 and earlier.

# Corrected pkts/Total pkts

This is a new path in R80.20+, and will always be zero unless a hardware-based accelerator card is present.

# Big Changes: Comparing SecureXL in R80.10 with R80.20+

Let's start with this table showing the eight available processing paths in R80.20+, their performance ranking (1=highest performance, 6=lowest performance), what type of core the processing occurs on, and a comparison to the three processing paths in R80.10 and earlier: