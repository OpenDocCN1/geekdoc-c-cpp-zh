```
for(it_port = (*p_vec_output_ports).begin(); it_port != (*p_vec_output_ports).end(); it_port++)
{
// Deref it_port to get ptr-to-CPort and then deref the
ptr-to-CPort to get CPort.
CPort *p_output_port = new CPort(**it_port, *this); // CPort copy
constructor
GetVectorOfOutputPorts().push_back(p_output_port); // add the
new port
}
```

The developer will have noticed the introduction of two public constant accessor methods to retrieve the number of addition and subtraction inputs. Hence, add the accessor methods with the declarations and definitions provided as follows.

+   1. int CSumBlock::GetNAddInputs(void) const
+   2. int CSumBlock::GetNSubtractInputs(void) const

```
int CSumBlock::GetNAddInputs() const
{
return m_iNAddInputs;
}
```

```
int CSumBlock::GetNSubtractInputs() const
{
return m_iNSubtractInputs;
}
```

Finally, the public virtual CopyBlockData() method with the prototype, virtual CBlock *CSumBlock::CopyBlockData(void), may be added as shown.

```
CBlock* CSumBlock::CopyBlockData()
{
// Create a new CSumBlock
CBlock *pBlock = new CSumBlock(*this);
return pBlock;
}
```

# 29.3.3.17 CTransferFnBlock Copy Constructor

Add the public CTransferFnBlock copy constructor function to the CTransferFnBlock class, with prototype, CTransferFnBlock::CTransferFnBlock(const CTransferFnBlock &blk), and edit it as shown.

```
CTransferFnBlock::CTransferFnBlock(const CTransferFnBlock &blk):
CBlock(blk)
{
m_strNumerCoeffs = blk.GetStringNumerCoeffs();
m_strDenomCoeffs = blk.GetStringDenomCoeffs();
m_dNumerVector = ConvertStringToDoubleVector(m_strNumerCoeffs,
m_iLengthNumer);
m_dDenomVector = ConvertStringToDoubleVector(m_strDenomCoeffs,
m_iLengthDenom);
}
```