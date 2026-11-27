```
```cpp
{ // Output signal data should already have been
  // entered by the user.
  valid = 0;
  sMsgTemp.Format( "\n PreliminarySignalPropagation()"
  "\n");
  sMsg=sMsgTemp;
  sMsgTemp.Format( "\n WARNING! Divide block has"
  unspecified output signal!\n" );
  sMsg=sMsgTemp;
  sMsgTemp.Format( "Please manually enter initial block"
  output signal data!\n" );
  sMsg=sMsgTemp;
  sMsgTemp.Format( "Aborting signal propagation!\n" );
  sMsg=sMsgTemp;
  AfxMessageBox( sMsg, nType, nIDHelp ); // msg. box
  return valid; // abort fn
} else // Perform OperateOnData() to generate the output
signal data
{
  t = t_init + t_cnt*delta_t;
  valid = (*it_blk) ->OperateOnData( t_cnt, t, delta_t );
  if( valid < 0 ) // OPERATIONAL ERROR: ABORT SIGNAL
PROPAGATION
  {
    sMsgTemp.Format( "\n PreliminarySignalPropagation()"
    "\n");
    sMsg=sMsgTemp;
    sMsgTemp.Format( "\n WARNING! Unsuccessful (non-"
    Output block) operation!\n" );
    sMsg=sMsgTemp;
    sMsgTemp.Format( "Aborting signal propagation!\n" );
    sMsg=sMsgTemp;
    AfxMessageBox( sMsg, nType, nIDHelp ); // msg. box
    valid = 0;
    return valid; // abort fn
  } // end valid
} // end j
} // end i
// Check preliminary signal propagation
// AfxMessageBox( sMsg, nType, nIDHelp );
return valid;
}
```
```

The purpose of the PreliminarySignalPropagation() function is to automatically generate initial signal values (x(t)), from a Source block to either an Output block or a loop-repeated block, which collectively form the initial guess vector x0 of (22.13), in preparation for computation of (22.17) by Newton iteration.