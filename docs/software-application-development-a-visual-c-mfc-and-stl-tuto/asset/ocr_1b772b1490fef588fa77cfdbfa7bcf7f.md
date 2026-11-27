```
{
    // Deref it_port to get ptr-to-CPort and then deref the
    // ptr-to-CPort to get CPort.
    CPort *p_output_port = new CPort(**it_port, *this); // CPort copy
    constructor
    GetVectorOfOutputPorts().push_back(p_output_port); // add the
    new port
    }
}
```

The developer will have noticed the accessor method to retrieve the input port name. Hence, add a public constant accessor method to the CSubsystemInBlock class with the following prototype, CString CSubsystemInBlock::GetInputPortName() const, and edit the function as shown.

```
CString CSubsystemInBlock::GetInputPortName() const
{
    return m_strInputPortName;
}
```

Finally, the public virtual CopyBlockData() method with the prototype, virtual CBlock *CSubsystemInBlock::CopyBlockData(void), may be added as shown:

```
CBlock* CSubsystemInBlock::CopyBlockData()
{
    // Create a new CSubsystemInBlock
    CBlock *pBlock = new CSubsystemInBlock(*this);
    return pBlock;
}
```

# 29.3.3.15 CSubsystemOutBlock Copy Constructor

Add the public CSubsystemOutBlock copy constructor function to the CSubsystemOutBlock class, with prototype, CSubsystemOutBlock::CSubsystemOutBlock(const CSubsystemOutBlock &blk), and edit it as shown.

```
CSubsystemOutBlock::CSubsystemOutBlock(const CSubsystemOutBlock &blk) : CBlock(blk)
{
    m_strOutputPortName = blk.GetOutputPortName();
    // Port Construction
    const vector<CPort*> *p_vec_input_ports = blk.
    GetVectorOfInputPortsCopy();
    vector<CPort*>::const_iterator it_port; // const iterator for
    const vector of CPort ptrs.
    for(it_port = (*p_vec_input_ports).begin(); it_port !=
    (*p_vec_input_ports).end(); it_port++)
    {
    // Defer it_port to get ptr-to-CPort and then defer the
    ptr-to-CPort to get CPort.
    CPort *p_input_port = new CPort(**it_port, *this); // CPort copy
    constructor
    GetVectorOfInputPorts().push_back(p_input_port); // add the
    new port
    }
}
```