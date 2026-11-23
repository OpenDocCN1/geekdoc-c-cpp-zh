```
public bool bThreadContinue // Continue property
{
    get { return m_bContinue; }
    set { m_bContinue = value; }
}
```

```
public RapIEnumDBThread(Control ctl, EventHandler dele,
    bool bVolume)
{
    m_bContinue = true;
    m_ctlInvokeTarget = ctl; // Who to call
    m_deleCallBack = dele; // How to call
    m_bVolume = bVolume;
}
```

```
/// <summary>
/// Run - Init function for enum thread
/// </summary>
/// <param name="bSubDirs"></param>
/// <returns></returns>
```

```
public bool Run()
{
    ThreadStart ts = null;
    ts = new ThreadStart(ThreadMainEnumDB);
    if (ts == null)
        return false;

    m_thrd = new Thread(ts);
    m_thrd.Start();
    return true;
}
```

```
private void ThreadMainEnumDB()
{
    if (m_bVolume) // Enumerate volumes.
    {
        Guid guid =
            new Guid("ffffffffffffffffffffffffffffffff");
        int chc = 32;
        string str = new String('\0', chc);
        while (RapI.CefNumDBVolumes(ref guid, str, chc) ==
            RapI.TRUE & m_bContinue)
        {
            strBuffer = str;
            iReason = INVOKE_ENUMDB_ENUMDB_NEWVOLUME;
            m_ctlInvokeTarget.Invoke(m_deleCallback);
        }
    }
    else // Enumerate databases.
    {
        Int16 cRecords = 0;
```