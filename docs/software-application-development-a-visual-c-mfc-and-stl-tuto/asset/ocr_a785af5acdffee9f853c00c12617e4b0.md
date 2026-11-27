```
{
   // Deref it_port to get ptr-to-CPort and then deref the
   // ptr-to-CPort to get CPort.
   CPort *p_output_port = new CPort(**it_port, *this); // CPort copy
   constructor
   GetVectorOfOutputPorts().push_back(p_output_port); // add the
   new port
}
```

Four constant accessor functions, with the prototypes given, need to be added to the CDivideBlock class to retrieve the member variables: edit these functions as shown.

+   1. int CDivideBlock::GetNMultiplyInputs(void) const
+   2. int CDivideBlock::GetNDivideInputs(void) const
+   3. int CDivideBlock::GetMultType(void) const
+   4. CString CDivideBlock::GetStringInitialSignal(void) const

```
int CDivideBlock::GetNMultiplyInputs() const
{
   return m_iNMultiplyInputs;
}
```

```
int CDivideBlock::GetNDivideInputs() const
{
   return m_iNDivideInputs;
}
```

```
int CDivideBlock::GetMultType() const
{
   return m_iMultType;
}
```

```
CString CDivideBlock::GetStringInitialSignal() const
{
   return m_strInitSignal;
}
```

Finally, the public virtual CopyBlockData() method with the prototype, virtual CBlock *CDivideBlock::CopyBlockData(void), may be added as shown.

```
CBlock* CDivideBlock::CopyBlockData()
{
   // Create a new CDivideBlock
   CBlock *pBlock = new CDivideBlock(*this);

   return pBlock;
}
```

# 29.3.3.8 CGainBlock Copy Constructor

Add the public CGainBlock copy constructor function to the CGainBlock class, with prototype, CGainBlock::CGainBlock(const CGainBlock &blk), and edit it as shown.

```
CGainBlock::CGainBlock(const CGainBlock &blk) :
   CBlock(blk)
{
   m_iGainType = blk.GetGainType();
   m_strGainValue = blk.GetStringGainValue();
   m_dGainMatrix = ConvertStringToDouble(m_strGainValue, m_iNrows, m_iNcols);
}
```