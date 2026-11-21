```
int width, height;
double upperX, upperY; // lowerX, lowerY;
int currentCol = 0;
int currentRow = 0;
double xStep, yStep;
public:
LoadMonitor (double ux, double uy, double lx, double ly, int w,
int h):upperX (ux), upperY (uy), width (w), height (h)
{
xStep = (lx - upperX) / width;
yStep = (upperY - ly) / height;
}
bool getNextBlock (BlockDescr & d, bool isDevice = false);
};
// returns true if the d structure is populated. False if work is
// done
bool LoadMonitor::getNextBlock (BlockDescr & d, bool isDevice)
{
lock_guard < mutex > lg (1);
if (currentRow == height)
return false;
// row-wise partitioning
d.upperY = upperY - yStep * currentRow;
d.upperX = upperX ;
d.stepX = xStep;
d.stepY = yStep;
d.height = 1;
d.startRow = currentRow;
if (isDevice)
{
if (height - currentRow < DEVICEALLOC)
return false;
currentRow += DEVICEALLOC;
d.height = DEVICEALLOC;
}
else
{
int toAlloc = (height - currentRow >= CPUALLOC) ? CPUALLOC :
height - currentRow;
currentRow += toAlloc;
d.height = toAlloc;
}
return true;
}
...
```