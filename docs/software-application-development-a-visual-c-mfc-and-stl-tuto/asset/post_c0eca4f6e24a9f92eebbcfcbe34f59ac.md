
```cpp
// Title: Block.h
#ifndef BLOCK_H
#define BLOCK_H      // inclusion guard
#include <vector>    // rqd. for vector (below)
using namespace std;
// User defined consts/vars.
const int FILE_IO_PRECISION = 20; // precision specifying no. of digits after decimal pt. (15 significant digits for a double)
const double PI = 3.14159265359; // pi in radians (rounded)
...
#endif
```

Kelley and Pohl indicate that a double, d, has an approximate precision of 15 significant figures and an approximate range of 10^-308 – 10^308, and then clarify by example that the statement d = 123.45123451234512345 will result in d being assigned a value stored approximately as d = 0.123451234512345 x 10^3 [4]. Hence, the precision of 20 significant digits set earlier is actually more than required; any extra digits present will be zeros.

The reason why a double involves only approximately 15 significant figures is because the double data type is represented by a 64-bit, base 2 number, according to the IEEE Standard for Floating-Point Arithmetic (IEEE 754-2008) [5]: Bit 1 is used to denote the sign, 11 bits to denote the exponent, and the remaining 52 bits to denote the fraction or significand (the total precision is in fact 53 bits). Salas and Hille [6] indicate that the log of a value x to the base p is

log_p x = \frac{\ln x}{\ln p} (25.1)

where

ln x = \log_e x (25.2)

is the natural logarithm and is defined as

L(x) = \int_0^x \frac{dt}{t}, x > 0 (25.3)

Hence, \log_2 2^{53} \cong 15.95, i.e., 53 binary digits (bits) of precision is equivalent to approximately 15 decimal digits.

### 25.4.2 WRITING CSYSTEMMODEL DATA TO A FILE

The CDiagramDoc::WriteDiagramEncDataToFile() function calls the WriteSystemModelDataToFile() function of the CSystemModel class, via the CSystemModel object, “m_SystemModel”, as shown in the earlier code.

- 1. Hence, add a public member function to the CSystemModel class with the prototype void CSystemModel::WriteSystemModelDataToFile(ofstream &fout), and edit it as shown.

- 2. This requires including the “fstream.h” (#include <fstream>) header file at the top of the “SystemModel.cpp” file just beneath the inclusion of the “stdafx.h” header file.

```cpp
void CSystemModel::WriteSystemModelDataToFile(ofstream &fout)
{
    char strVar[_L_FILE_IO_STR];		// local string var
    list<CBlock*>::iterator it_blk;		// blk list iterator
    list<CConnection*>::iterator it_con;	// iterator for list of CConnection ptrs.

    // AfxMessageBox("\n CSystemModel::WriteSystemModelDataToFile()\n",
    MB_OK, 0);

    // Write member data to file.
    strcpy(strVar, m_strModelName);
    fout << strVar << endl;

    fout << m_dATOL << endl;
    fout << m_dRTOL << endl;
    fout << m_dTimeStart << endl;
    fout << m_dTimeStepSize << endl;
    fout << m_dTimeStop << endl;

    strcpy(strVar, m_strIntegrationMethod);
    fout << strVar << endl;

    strcpy(strVar, m_strTimeStepType);
    fout << strVar << endl;

    strcpy(strVar, m_strWarning);
    fout << strVar << endl;

    // Iterate through the block list calling WriteBlockDataToFile()
    for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end();
        it_blk++)
    {
        (*it_blk)->WriteBlockDataToFile(fout);
    }

    // Iterate through the connection list calling
    WriteConnectionDataToFile()
    for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
    {
        (*it_con)->WriteConnectionDataToFile(fout);
    }
}
```

The WriteSystemModelDataToFile() function simply writes the values of the CSystemModel variables directly to the output file and iterates over the block and connection lists calling the WriteBlockDataToFile() and WriteConnectionDataToFile() functions, respectively. The reader will have noticed that the ofstream object "fout" with the operator "<<" cannot write CString data directly to a file but rather only character arrays; hence, the CString member variables are converted to character arrays using strcpy(), prior to being written to a file.

- 3. The developer will have recognized that the length of the character arrays is defined by "_L_FILE_IO_STR"; hence, add this as a constant integer to the "Block.h" header file as shown in bold in the following code excerpt.

```cpp
// Title: Block.h
#ifndef BLOCK_H
#define BLOCK_H     // inclusion guard

#include <vector>   // required. for vector (below)
using namespace std;

// User defined consts/vars.
const int FILE_IO_PRECISION = 20; // precision specifying no. of digits after decimal pt. (15 significant digits for double)
const int _L_FILE_IO_STR = 100;    // length of string used in file I/o
const double PI = 3.14159265359;  // pi in radians (rounded)
...
#endif
```

### 25.4.3 WRITING CBLOCK DATA TO A FILE

The WriteSystemModelDataToFile() function shown earlier calls the WriteBlockDataToFile() function upon the pointer-to-CBlock object when iterating over the block list. Then, based upon the run-time derived-block type, the correct derived block's WriteBlockDataToFile() function will be called.

- 1. Hence, add a public virtual member function to the CBlock class with the prototype virtual void CBlock::WriteBlockDataToFile(ofstream &fout).
- 2. Edit the function as shown to write CBlock-specific member data to a file and to call the contained CBlockShape object's WriteBlockShapeDataToFile() function and the CPort object's WritePortDataToFile() method.
- 3. Finally, include the "fstream.h" header file (#include <fstream>) at the top of the "Block.cpp" source file, just beneath the inclusion of the "stdafx.h" header file.

```cpp
void CBlock::WriteBlockDataToFile(ofstream &fout)
{
    char strBlockName[_L_FILE_IO_STR]; // local string reflecting m_strBlockName
    vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs

    // AfxMessageBox("\n CBlock::WriteBlockDataToFile()\n", MB_OK, 0);

    // Write CBlock member data to file.
    strcpy(strBlockName, m_strBlockName);
    fout << strBlockName << endl;
    fout << m_ptBlockPosition.x << " " << m_ptBlockPosition.y << endl;
    fout << m_vecOutputPorts.size() << " " << m_vecOutputPorts.size()
    << endl;

    // Write CBlockShape member data to file
    m_BlockShape.WriteBlockShapeDataToFile(fout);

    // Write CPort member data to file
    // Input ports
    for(it_port = m_vecInputPorts.begin(); it_port != m_vecInputPorts.end();
    it_port++)
    {
       (*it_port)->WritePortDataToFile(fout);
    }
    // Output ports
    for (it_port = m_vecOutputPorts.begin(); it_port != m_vecOutputPorts.end();
         it_port++)
    {
       (*it_port)->WritePortDataToFile(fout);
    }
}
```

### 25.4.4 WRITING CBLOCKSHAPE DATA TO A FILE

The WriteBlockDataToFile() function of the base CBlock class calls the WriteBlockShapeDataToFile() function via the contained “m_BlockShape” member object.

- 1. Add a public member function to the CBlockShape class with the prototype
   void CBlockShape::WriteBlockShapeDataToFile(ofstream &fout).
- 2. Edit the function as shown to simply write the CBlockShape member data to a file.

```cpp
void CBlockShape::WriteBlockShapeDataToFile(ofstream &fout)
{
   //AfxMessageBox("\n CBlockShape::WriteBlockShapeDataToFile()\n",
   // MB_OK, 0);
   // Write CBlockShape member data to file.
   fout << m_dBlockWidth << " " << m_dBlockHeight << endl;
   fout << m_eBlockShape << endl;
   fout << m_eBlockDirection << endl;
}
```

### 25.4.5 WRITING CPORT DATA TO A FILE

The CBlock::WriteBlockDataToFile() function iterates over the vector of input and output ports calling the CPort::WritePortDataToFile() function on the pointer-to-CPort object. This delegation of file input/output responsibility allows the CPort class to write the relevant port-based data to a file.

- 1. Add a public member function to the CPort class with the prototype void
   CPort::WritePortDataToFile(ofstream &fout).
- 2. Edit the function as shown to write the relevant port member data to a file.

```cpp
void CPort::WritePortDataToFile(ofstream &fout)
{
   char strPortName[_L_FILE_IO_STR]; // char array reflecting m_strPortName
   //AfxMessageBox("\n CPort::WritePortDataToFile()\n", MB_OK, 0);
   // Write CPort member data to file
   strcpy(strPortName, GetPortName());
   fout << GetPositionAngle() << " " << strPortName << endl;
   fout << m_ePortArrowDirec << endl;
}
```
