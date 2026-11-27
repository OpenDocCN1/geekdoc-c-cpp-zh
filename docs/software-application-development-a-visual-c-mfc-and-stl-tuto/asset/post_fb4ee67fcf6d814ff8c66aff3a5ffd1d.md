
```
//AfxMessageBox("\n CConnection::ReadConnectionDataFromFile()\n",
MB_OK, 0);
// Read CConnection member data from file
fin >> strVar; // connection string ID
fin >> m_ptHead.x;
fin >> m_ptHead.y;
fin >> m_ptTail.x;
fin >> m_ptTail.y;
fin >> n_bend_pts;
for(i=0; i<n_bend_pts; i++)
{
fin >> point.x >> point.y;
m_LetBendPoints.push_back(point);
}
}
```

## 25.5.3 READING CBLOCK DATA FROM A FILE

The ReadBlockDataFromFile() function in the base CBlock class is used to read in the basic block data for each block. Hence, a virtual function is required, which is to be overridden by all the derived block classes with a method of the same name.

- 1. Add a public virtual member function to the CBlock class with the following prototype:
  virtual void CBlock::ReadBlockDataFromFile(ifstream &fin).
- 2. Edit the function as shown to read in the block data in the same order as it was written out by the WriteBlockDataToFile() function given in the previous section, and to call the CBlockShape and CPort data-reading functions.

```
void CBlock::ReadBlockDataFromFile(ifstream &fin)
{
int i;
int n_extra_ports; // no. of extra input ports than
the constructed amount
int n_input_ports; // no. of input ports
int n_output_ports; // no. of output ports
char strBlockName[L_FILE_IO_STR]; // local string reflecting
m_strBlockName
CPort *p_port = NULL; // pointer-to-CPort
vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs.
//AfxMessageBox("\n CBlock::ReadBlockDataFromFile()\n", MB_OK, 0);
// READ CBLOCK MEMBER DATA FROM FILE
fin >> strBlockName;
m_strBlockName = strBlockName;
fin >> m_ptBlockPosition.x >> m_ptBlockPosition.y;
fin >> n_input_ports >> n_output_ports;
// READ CBLOCKSHAPE MEMBER DATA FROM FILE
m_BlockShape.ReadBlockShapeDataFromFile(fin);
// READ CPORT MEMBER DATA FROM FILE
// Add more ports to block if necessary: the CSumBlock and CDivideBlock could have more ports than the constructed amount
n_extra_ports = n_input_ports - m_vecInputPorts.size();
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

## 25.5.4 READING CBLOCKSHAPE DATA FROM A FILE

The base CBlock's ReadBlockDataFromFile() function shown earlier calls the CBlockShape's ReadBlockShapeDataFromFile() function upon the CBlockShape object, "m_BlockShape".

- 1. Add a public member function to the CBlockShape class with the following prototype: void CBlockShape::ReadBlockShapeDataFromFile(ifstream &fin).
- 2. Edit the function as shown to read in the block shape data in the same order it was written out by the WriteBlockShapeDataToFile() function.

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
    m_eBlockDirection = static_cast<EBlockDirection>(l_e_block_direction);
}
```

## 25.5.5 READING CPORT DATA FROM A FILE

The CBlock's ReadBlockDataFromFile() function reconstructs the vector of input and output ports based on information read from a file. The CPort object properties are then set via a call to ReadPortDataFromFile() for all the input and output ports in the same order in which their properties were written to a file.

- 1. Add a public member function to the CPort class with the following prototype: void CPort::ReadPortDataFromFile(ifstream &fin).
- 2. Edit the function as shown to read the CPort data in the same order it was written out by the WritePortDataToFile() function.

```
void CPort::ReadPortDataFromFile(ifstream &fin)
{
    int l_e_port_arrow_direc; // local port arrow direction
    char strPortName[L_FILE_IO_STR]; // char array reflecting
    m_strPortName
    //AfxMessageBox("\n CPort::ReadPortDataFromFile()\n", MB_OK, 0);
    // Read CPort member data from file
    fin >> m_dPortPositionAngle >> strPortName;
    m_strPortName = strPortName;
    fin >> l_e_port_arrow_direc;
    m_ePortArrowDirec = static_cast<EPortArrowDirection>(l_e_port_arrow_direc);
    // Calculate the port position based on the m_dPortPositionAngle
    // (already having been set)
    CalculatePortPosition();
}
```

The reader will notice the call to CalculatePortPosition() to calculate the port position from the port position angle member variable, "m_dPortPositionAngle": this calculates the port's position and stores it in the member variable, "m_ptPortPosition".

## 25.5.6 READING DERIVED-BLOCK CLASS DATA FROM A FILE

All the CBlock-derived classes each have their own implementation of the virtual ReadBlockDataFromFile() function, to read in the class member data from the ifstream object, "fin".

### 25.5.6.1 CConstantBlock::ReadBlockDataFromFile()

The CConstantBlock's ReadBlockDataFromFile() function is called upon the pointer-to-CBlock after a new CConstantBlock is created in the CSystemModel's ReadSystemModelDataFromFile() function as shown earlier.

- 1. Add a public virtual member function to the CConstantBlock class with the following prototype: virtual void CConstantBlock::ReadBlockDataFromFile(ifstream &fin).
- 2. Edit the function as shown to read in the base CBlock class' member data before reading in the CConstantBlock data members.

## Serialization

```
void CConstantBlock::ReadBlockDataFromFile(ifstream &fin)
{
    int i;
    int j;
    // AfxMessageBox("\n CConstantBlock::ReadBlockDataFromFile()\n",
    //     MB_OK, 0);
    // MEMORY DELETE - delete data matrix whose memory was allocated in
    // CConstantBlock::CConstantBlock()
    if(m_dConstMatrix != NULL)
    {
        for(i=0; i<m_nInrows; i++)
        {
            delete [] m_dConstMatrix[i];
        }
        delete [] m_dConstMatrix;
    }
    // Reset member vars.
    m_dConstMatrix = NULL;
    m_nInrows = 0;
    m_nIncols = 0;
    // Read CBlock member data from file
    CBlock::ReadBlockDataFromFile(fin);
    // Read CConstantBlock member data from file
    fin >> m_nInrows;
    fin >> m_nIncols;
    // MEMORY NEW - allocate memory to hold data being read in from a
    // file
    m_dConstMatrix = new double *[m_nInrows];
    for(i=0; i<m_nInrows; i++)
    {
        m_dConstMatrix[i] = new double[m_nIncols]; // allocate an array
        // of doubles, return & to matrix[i]
    }
    // Read in the constant matrix
    for(i=0; i<m_nInrows; i++)
    {
        for(j=0; j<m_nIncols; j++)
        {
            fin >> m_dConstMatrix[i][j];
        }
    }
    // Assign the member string using the double data
    ConvertDoubleMatrixToString(m_strConstValue, m_dConstMatrix,
        m_nInrows, m_nIncols);
}
```

The initial construction of a CConstantBlock object in the CSystemModel's ReadSystemModelDataFromFile() function results in a default construction which initializes the CConstantBlock's member variables. However, as the data being read from a file may be of arbitrary size, the initial constant matrix, 'm_dConstMatrix', needs its existing memory deallocated and new memory allocated of the appropriate size.
