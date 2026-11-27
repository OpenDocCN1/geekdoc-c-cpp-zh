```
if (n_extra_ports > 0)
{
    for (i=0; i<n_extra_ports; i++)
    {
        p_port = new CPort(*this);
        m_vecInputPorts.push_back(p_port);
    }
}
// Input ports
for (it_port = m_vecInputPorts.begin(); it_port != m_vecInputPorts.end();
        it_port++)
{
    (*it_port)->ReadPortDataFromFile(fin);
}
// Output ports
for (it_port = m_vecOutputPorts.begin(); it_port != m_vecOutputPorts.end();
        it_port++)
{
    (*it_port)->ReadPortDataFromFile(fin);
}
}
```

The derived-block constructors set a default number of input and output ports for each block type, e.g., the Derivative block has one input and one output port. However, the Sum and Divide blocks have a user-defined number of input ports that could exceed the default setting. Hence, if the number of input ports being read in from a file is larger than the default value, extra ports are constructed and added to the vector of input ports, before their data are read using ReadPortDataFromFile().

# 25.5.4 READING CBLOCKSHAPE DATA FROM A FILE

The base CBlock's ReadBlockDataFromFile() function shown earlier calls the CBlockShape's ReadBlockShapeDataFromFile() function upon the CBlockShape object, "m_BlockShape".

+   1. Add a public member function to the CBlockShape class with the following prototype: void CBlockShape::ReadBlockShapeDataFromFile(ifstream &fin).
+   2. Edit the function as shown to read in the block shape data in the same order it was written out by the WriteBlockShapeDataToFile() function.

```
void CBlockShape::ReadBlockShapeDataFromFile(ifstream &fin)
{
    int l_e_block_shape;        // local EBlockShape
    int l_e_block_direction;    // local EBlockDirection

    // AfxMessageBox("\n CBlockShape::ReadBlockShapeDataFromFile()\n",
    // MB_OK, 0);

    // Read CBlockShape member data from file
    fin >> m_dBlockWidth >> m_dBlockHeight;

    fin >> l_e_block_shape;
    m_eBlockShape = static_cast<EBlockShape>(l_e_block_shape);

    fin >> l_e_block_direction;
    m_eBlockDirection = static_cast<EBlockDirection>(l_e_block_
    direction);
}
```