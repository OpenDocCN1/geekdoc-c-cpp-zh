```
IntPtr pfdBall = IntPtr.Zero;
Rapi.CeFindAllDatabases(0,
    Rapi.FAD_FAD_NAME | Rapi.FAD_FAD_NUM_RECORDS,
    ref cRecords,
    ref pfdBall);
IntPtr pfdB = pfdBall;
while (cRecords > 0)
{
    // Set pointer to next record.
    Rapi.CeFind_FIND_DATA dfdb =
        (Rapi.CEDB_FIND_DATA) Marshal.PtrToStructure(
        pfdB, typeof(Rapi.CEDB_FIND_DATA));
    // Post name to listbox.
    strBuffer = dfdb.DbInfo.szDbaseName + " (" +
        dfdb.DbInfo.wNumRecords + " records)";
    itReason = INVOKE_ENUMDB.ENUMDB_NEWDATABASE;
    m_ctlInvokeTarget.Invoke(m_deleCallback);
    // Get ready for next loop.
    pfdB = (IntPtr)((int)pfdB + Marshal.SizeOf(dfb));
    cRecords--;
} // while

// Free memory returned by CeFindAllDatabases.
Rapi.CeRapiFreeBuffer(pfdBall);
} // if

// Notify main thread that we are done.
itReason = INVOKE_ENUMDB.ENUMDB_COMPLETE;
m_ctlInvokeTarget.Invoke(m_deleCallback);

// Mark thread as done.
m_thrd = null;
} // RapiEnumDBThread
} // ShowDatabases
```

# 9.3 Detecting Changes in Device Connection State

ActiveSync provides two ways to let you know that a device has created a connection. We call one method the auto-start method and the other the call-back method. The first is simple but crude, while the second involves more code but is also more elegant. You install both with registry entries in the desktop registry.