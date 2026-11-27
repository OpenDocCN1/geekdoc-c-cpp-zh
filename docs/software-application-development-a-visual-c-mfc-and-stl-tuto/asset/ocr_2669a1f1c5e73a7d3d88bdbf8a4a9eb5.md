```
list<CConnection*>::iterator it_con; // connection iterator
list<CPoint*>::iterator it_pt; // bend points iterator
// Init extreme point to the origin.
ptMax.x = 0;
ptMax.y = 0;
// ITERATE THROUGH BLOCK LIST
...
// ITERATE THROUGH ALL CONNECTIONS
...
// ITERATE THROUGH ANNOTATION LIST
for (it_an = m_lstAnnotation.begin(); it_an != m_lstAnnotation.end(); it_an++)
{
// Dimensions
ptAnPosn = (*it_an)->GetPosition();
an_text_size = (*it_an)->GetOutputTextSize();
// Annotation string extreme point coords
ptTemp.x = ptAnPosn.x + an_text_size.cx;
ptTemp.y = ptAnPosn.y + an_text_size.cy;
if (ptTemp.x > ptMax.x)
{
ptMax.x = ptTemp.x;
}
if (ptTemp.y > ptMax.y)
{
ptMax.y = ptTemp.y;
}
}
return ptMax;
```

Later in the development, the CSystemModel::DetermineDiagramCoordinateMinima() method will be used to obtain diagram-entity coordinate minima, to be returned as a pseudo minimum CPoint argument. Hence, augment the function as shown in bold in the following in a similar manner to that shown earlier.

```
CPoint CSystemModel::DetermineDiagramCoordinateMinima()
{
int pt_rad = 5; // radius of a bend point
(assume fixed and small)
int int_max = 2147483647; // INT_MAX = 2147483647.
double blk_height; // block width
double blk_width; // block height
CPoint ptAnPosn; // annotation position
CPoint ptBend; // bend point
CPoint ptBlkPosn; // block position
CPoint ptHead; // connection head point
CPoint ptMin; // pseudo minimum point
(minimum coords may be from diff. elements)
CPoint ptTail; // connection tail point
CPoint ptTemp; // temporary point
list<CAnnotation*>::iterator it_an; // annotation iterator
```