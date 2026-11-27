

```
fout << m_ptPosition.x << " " << m_ptPosition.y << endl;
fout << m_sOutputTextSize.cx << " " << m_sOutputTextSize.cy << endl;
fout << m_iSize << endl;

strcpy(strVar, m_strAnnotation);
fout << strVar << endl;

strcpy(strVar, m_strColor);
fout << strVar << endl;

strcpy(strVar, m_strFont);
fout << strVar << endl;

strcpy(strVar, m_strStyle);
fout << strVar << endl;
}
```

开发者会注意到字符数组 "strVar" 的使用，这是必需的，因为 ofstream 对象 "fout" 与运算符 "<<" 并非设计用于写出 CString 数据，而是字符数组。

- 2. 在 "Annotation.h" 头文件的类声明之前包含文件流头文件 "fstream.h"（#include <fstream），因为它声明了一个 "ofstream" 对象 "fout"。
- 3. 此外，在包含的头文件下方添加 "using namespace std" 以适配 "ofstream" 标识符，如以下头文件中粗体所示。
- 4. 最后，在 "Annotation.cpp" 源文件顶部包含 "Block.h" 头文件，因为用于文件输入/输出的字符串长度 L_FILE_IO_STR 在此文件中定义。

```
// Annotation.h: interface for the CAnnotation class.
//
//////////////////////////////////////////////////////////////////////

#if !defined(AFX_ANNOTATION_H__DE65EA5D_AEE5_456C_97DD_9BEA04B3ACE2__INCLUDED_)
#define AFX_ANNOTATION_H__DE65EA5D_AEE5_456C_97DD_9BEA04B3ACE2__INCLUDED_

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000

#include <fstream> // rqd. for serialization
using namespace std; // rqd. of ofstream

class CAnnotation
{
void WriteAnnotationDataToFile(ofstream &fout);
...
};

#endif // !defined(AFX_ANNOTATION_H__DE65EA5D_AEE5_456C_97DD_9BEA04B3ACE2__INCLUDED_)
```

### 30.10.1.2 CAnnotation::ReadAnnotationDataFromFile()

注释数据可以通过数据读取函数和输入文件流 "ifstream" 对象（以下记为 "fin"）从模型数据文件中读取。因此，向 CAnnotation 类添加一个公共成员函数，原型为 void CAnnotation::ReadAnnotationDataFromFile(ifstream &fin)，并按所示进行编辑。读取和写入操作必须按相同顺序进行，以保持一致性。

```
void CAnnotation::ReadAnnotationDataFromFile(ifstream &fin)
{
    char strVar[L_FILE_IO_STR]; // char array used with fin

    // Read CAnnotation member data from file
    fin >> strVar; // connection string ID
    fin >> m_ptPosition.x;
    fin >> m_ptPosition.y;
    fin >> m_sOutputTextSize.cx;
    fin >> m_sOutputTextSize.cy;
    fin >> m_iSize;

    // Annotation string
    while(fin.getline(strVar, L_FILE_IO_STR, '\\n'))
    {
        // If string not empty then assume string on line is correct
        if(strcmp(strVar, "") != 0)
        {
            m_strAnnotation = strVar;
            break;
        }
    }

    // Annotation color
    while(fin.getline(strVar, L_FILE_IO_STR, '\\n'))
    {
        // If string not empty then assume string on line is correct
        if(strcmp(strVar, "") != 0)
        {
            m_strColor = strVar;
            break;
        }
    }

    // Font string
    while(fin.getline(strVar, L_FILE_IO_STR, '\\n'))
    {
        // If string not empty then assume string on line is correct
        if(strcmp(strVar, "") != 0)
        {
            m_strFont = strVar;
            break;
        }
    }

    // Style string
    while(fin.getline(strVar, L_FILE_IO_STR, '\\n'))
    {
        // If string not empty then assume string on line is correct
        if(strcmp(strVar, "") == 0)
        {
            m_strStyle = strVar;
            break;
        }
    }
    // Create the annotation font m_fAnnotationFont
    CreateAnnotationFont(m_fAnnotationFont);
}
```

开发者会注意到在从文件读取 CAnnotation 数据后调用 CreateAnnotationFont()。这是必需的，因为 CFont 成员变量 "m_fAnnotationFont" 未被序列化，而是需要使用其他成员变量进行创建（参见第 30.3.2.4 节中提供的 CAnnotation::CreateAnnotationFont() 方法定义）。

## 30.10.2 CSystemModel 类序列化

考虑进行序列化的 CSystemModel 数据在前一章中已介绍，其中只需要序列化 double 和 CString 类型数据，如表 30.6（常规样式）所示。尽管项目中已添加 CAnnotation 类，且 CSystemModel 类拥有注释对象列表 "m_lstAnnotation" 和控制其显示的变量 "m_bDrawAnnotationFlag"，但这些新项目（斜体所示）无需序列化。

CSystemModel 序列化函数 WriteSystemModelDataToFile() 和 ReadSystemModelDataFromFile() 现在需要扩展以支持列表

**表 30.6 CSystemModel 序列化数据：数据类型、成员变量和描述**

| 数据类型 | 成员变量 | 描述 |
| :--- | :--- | :--- |
| int | m_bDrawAnnotationFlag | 绘制注释标志 |
| int | m_iModelStatusFlag | 模型状态标志 |
| int | m_nOutputBlocks | 模型输出块数量 |
| int | m_nSourceBlocks | 模型源块数量 |
| int | m_nSourceLoopTours | 源到循环重复块的巡回数量 |
| int | m_nSourceOutputTours | 源到输出块的巡回数量 |
| double | m_dATOL | 绝对误差容差参数 |
| double | m_dRTOL | 相对误差容差参数 |
| double | m_dTimeStart | 仿真开始时间 |
| double | m_dTimeSize | 仿真停止大小 |
| double | m_dTimeStep | 仿真步长 |
| CString | m_strIntegrationMethod | 集成方法：Euler、Runge-Kutta |
| CString | m_strModelName | 当前系统模型名称 |
| CString | m_strTimeStepType | 时间步长类型：固定步长或可变步长 |
| CString | m_strWarning | 诊断警告消息 |
| list<int>* | m_lstSourceLoopTour | 源循环块巡回数组列表 |
| list<int>* | m_lstSourceOutputTour | 源输出块巡回数组列表 |
| list<CAnnotation>* | m_lstAnnotation | 注释列表 |
| list<CBlock>* | m_lstBlock | 块列表 |
| list<CConnection>* | m_lstConnection | 连接列表 |
| list<CConnection>* | m_lstConnectionError | 断开连接列表 |

未阴影条目将被序列化。

CAnnotation 对象，"m_lstAnnotation"。数据写入函数只需遍历注释列表，并对指向 CAnnotation 的指针调用 CAnnotation::WriteAnnotationDataToFile() 方法，如以下粗体所示。

```
void CSystemModel::WriteSystemModelDataToFile(ofstream &fout)
{
	char strVar[L_FILE_IO_STR];
	list<CAnnotation*>::iterator it_an; // annotation list iterator
	list<CBlock*>::iterator it_blk; // blk list iterator
	list<CConnection*>::iterator it_con; // connection list iterator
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
	for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
	{
		(*it_blk)->WriteBlockDataToFile(fout);
	}
	// Iterate through the connection list calling
	// WriteConnectionDataToFile()
	for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end();
	it_con++)
	{
		(*it_con)->WriteConnectionDataToFile(fout);
	}
	// Iterate through the annotation list calling
	// WriteAnnotationDataToFile()
	for(it_an = m_lstAnnotation.begin(); it_an != m_lstAnnotation.end();
	it_an++)
	{
		(*it_an)->WriteAnnotationDataToFile(fout);
	}
}
```

数据读取方法 ReadSystemModelDataFromFile() 使用 while 循环遍历输入数据文件的内容，逐行读取直到文件末尾。使用 strcmp() 进行字符串比较，以筛选表示要重建的对象类型的标识符

