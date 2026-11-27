# Contents of ImageMap.cpp

```
#include "ImageMap.cpp"
//
// Add an array of coordinates to the image map *
// *
void ImageMap::add(COORD coordarray[])
{
  for(int K = 0; coordarray[K].x != -1; K++)
  {
    push_back(coordarray[K]);
  }
}
//
// Allow an array of shorts to be converted to *
// an array of COORDs. This simplifies the *
// initialization process for an image *
// *
void ImageMap::add(short *coordshorts)
{
  COORD *coord = reinterpret_cast<COORD *>(coordshorts);
  add(coord);
}
//
// Show an image at a given position. The image is *
// drawn using the character ch *
// *
void ImageMap::display(int char ch, int col, int row)
{
  list<COORD>::iterator iter = this->begin();
  for ( ; iter != this->end(); iter++)
  {
    COORD currentPos = *iter++;
    currentPos.X = col + iter->X;
    currentPos.Y = row + iter->Y;
    SetConsoleCursorPosition(console, currentPos);
    cout << ch << endl;
  }
}
```

Program 17-11