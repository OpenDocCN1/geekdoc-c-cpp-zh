![](bbox=[0.18, 0.11, 0.85, 0.66])

# FIGURE 4.4 Organization of Code4A showing all the functions.

```
class CCode4A:public CFrameWnd
{
private:
    int idc;
    int Sv, Dv;
    int Pv[N+1];
    bool fv[N+1];
    CButton BnGraph,bCompute;
    CPoint home, end;
    CFont fHelvetica,fArial;
    CEdit eSv, eDv;
typedef struct
```