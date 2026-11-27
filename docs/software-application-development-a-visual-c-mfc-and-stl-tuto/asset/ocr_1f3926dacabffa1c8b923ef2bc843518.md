# 17.5 ADD ACCESSOR METHODS TO THE CPORT CLASS

The direction of the port arrows needs to be obtained and then modified using the GetPortArrowDirection() and SetPortArrowDirection() functions, respectively. Since these functions relate to CPort objects, they need to be added to the CPort class: their declarations and definitions are as follows.

+   1. EPortArrowDirection CPort::GetPortArrowDirection(void) const

+   2. void CPort::SetPortArrowDirection(EPortArrowDirection e_port_direc)

```
EPortArrowDirection CPort::GetPortArrowDirection() const
{
    return m_ePortArrowDirec;
}
void CPort::SetPortArrowDirection(EPortArrowDirection arrow_direc)
{
    m_ePortArrowDirec = arrow_direc;
}
```

# 17.6 TEST THE APPLICATION

Now the application may be built and run; the user can place blocks on the palette and attach connections to the ports and then reverse the block direction such that the connections remain attached to their corresponding ports, as shown in Figure 17.1. Then, upon using the Divide and Sum block dialog windows, DivideBlockDialog and SumBlockDialog, respectively, for parameter input, the ports are reset to their default right-facing directions.

![](bbox=[0.105, 0.515, 0.895, 0.865])

FIGURE 17.1 Reversing block direction: (a) connections attached in the feed-forward direction, (b) blocks reversed with connections attached to corresponding ports, (c) detachment of connections showing correct port arrow directions, and (d) default block-dialog-based port resetting.