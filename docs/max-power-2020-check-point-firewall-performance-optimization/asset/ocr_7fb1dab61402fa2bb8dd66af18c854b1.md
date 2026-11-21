although these types of issues are rare. The Check Point Technical Assistance Center (TAC) can provide the latest NIC driver version (in single hotfix form) for your firewall's version if you'd prefer not to install the latest Jumbo Hotfix Accumulator. But what if you're seeing some driver names that were not mentioned above? Consult the following table:

# Table 1: Vendor Summary of NIC Driver Names Shown by ethtool

| Driver Name | NIC Vendor | Notes |
|---|---|---|
| e1000, e1000e, igb, ixgbe, i40e, i40evf, w83627 | Intel | Recommended with latest GA Jumbo Hotfix loaded |
| mlx5_core, mlx_compat | Mellanox | Relatively new 25/40Gbit+ fiber card for newer appliances only |
| bge, tg3 | Broadcom | Not recommended for use with production traffic |
| be2net | Emulex | Not recommended for use with production traffic |
| sk98lin | SysKonnect/Marvell | Obsolete |

# Don't Do It: Broadcom & Emulex NICs

If some or all of your firewall NICs are manufactured by Broadcom, Emulex or even the very old SysKonnect/Marvell, I've got a bit of bad news for you. I've encountered performance problems every single time I've dealt with these brands of NIC; they are never included on newer Check Point firewall appliances for this reason. On numerous occasions involving open hardware firewalls, I've moved network connections away from these lousy NICs (which are usually built-in to the motherboard of an open server) to Intel-branded NICs added in an expansion slot, and seen at least a doubling of performance with no additional tuning whatsoever. While the tuning principles in this book will still apply, I'm afraid you will be facing an uphill battle performance-wise if NIC brands other than Intel or Mellanox are in use