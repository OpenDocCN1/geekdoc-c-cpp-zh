```
public bool Init()
{
    System.Guid IID_IdccMan = new
    System.Guid("7A888841-AB12-11CF-8011-00ACA90BAF78");
    System.Guid CLSID_Dcman = new
    System.Guid("499CC020-A766-11CF-8011-00ACA90BAF78");
    IDccMan [] pTempArray = new IDccMan[1];
    int iErr = CoCreateInstance(ref CLSID_Dcman, null,
    CLSCTX_INPROC_SERVER, ref IID_IdccMan, pTempArray);
    if (pTempArray[0] == null)
    {
        return false;
    }
    m_pDccMan = pTempArray[0];
    return true;
}
```

```
/// <summary>
/// Enable - Toggle Advise Sink operation
/// </summary>
/// <param name="bEnable">*/<param>
public void Enable(bool bEnable)
{
    if(bEnable && m_iAdviseSinkContext == 0)
    {
        IDccManSink idcc = (IDccManSink)this;
        m_pDccMan.Advise(idcc, ref m_iAdviseSinkContext);
    }
    if (!bEnable && m_iAdviseSinkContext != 0)
    {
        m_pDccMan.Unadvise(m_iAdviseSinkContext);
        m_iAdviseSinkContext = 0;
    }
}
```

```
//
// IDccManSink interface functions
//
public int OnLogAnswered() { return 0; } // Line detected
public int OnLogActive() { return 0; } // Line active
```

```
/// <summary>
/// OnLogiPaddr - First event when it makes sense to
/// try to do any real work with target device
/// </summary>
/// <param name="dwIPaddr">*/<param>
/// <returns></returns>
```