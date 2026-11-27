# 29.3.3.12 CSignalGeneratorBlock Copy Constructor

Add the public CSignalGeneratorBlock copy constructor function to the CSignalGeneratorBlock class, with prototype, CSignalGeneratorBlock::CSignalGeneratorBlock(const CSignalGeneratorBlock &blk), and edit it as shown:

```
CSignalGeneratorBlock::CSignalGeneratorBlock(const CSignalGeneratorBlock &blk):
CBlock(blk)
{
    m_dAmplitude = blk.GetAmplitude();
    m_dFrequency = blk.GetFrequency();
    m_dPhase = blk.GetPhase();
    m_strFnType = blk.GetFnType();
    m_strUnits = blk.GetUnits();

    // Port Construction
    const vector<CPort*> *p_vec_output_ports = blk.
    GetVectorOfOutputPortsCopy();
    vector<CPort*>::const_iterator it_port; // const iterator for
    const vector of CPort ptrs.
    for(it_port = (*p_vec_output_ports).begin(); it_port
    != (*p_vec_output_ports).end(); it_port++)
    {
    // Defer it_port to get ptr-to-CPort and then deref the
    // ptr-to-CPort to get CPort.
    CPort *p_output_port = new CPort(**it_port, *this); // CPort copy
    constructor
    GetVectorOfOutputPorts().push_back(p_output_port); // add the
    new port
    }
}
```

The developer will have noticed the introduction of five new public constant member functions to access the private member data of the CSignalGeneratorBlock class. Hence, add the accessor methods with the declarations and definitions provided as follows.

+   1. double CSignalGeneratorBlock::GetAmplitude() const
+   2. double CSignalGeneratorBlock::GetFrequency() const
+   3. double CSignalGeneratorBlock::GetPhase() const
+   4. CString CSignalGeneratorBlock::GetFnType() const
+   5. CString CSignalGeneratorBlock::GetUnits() const

```
double CSignalGeneratorBlock::GetAmplitude() const
{
    return m_dAmplitude;
}
```

```
double CSignalGeneratorBlock::GetFrequency() const
{
    return m_dFrequency;
}
```

```
double CSignalGeneratorBlock::GetPhase() const
{
    return m_dPhase;
}
```