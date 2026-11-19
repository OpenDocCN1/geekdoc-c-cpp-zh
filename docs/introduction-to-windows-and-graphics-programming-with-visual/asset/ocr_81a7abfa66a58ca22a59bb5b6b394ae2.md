statements of the for loop then use a MoveTo and a LineTo to place each scaled line on the screen. The variable m_ZoomMult was initially set to m_ZoomMult = 1 in the view class constructor function so that the first drawing of the face is at normal size as defined in the OnNewDocument function. As the touch screen is used, OnGestureZoom will make adjustments to m_ZoomMult.

The function StartUpDisplay shown in line 07 of OnDraw outputs an initial display of start-up information after it performs a check of the touch screen capabilities. Table 10.3 shows the coding of the StartUpDisplay function which simply added to the view class as a member function. In Table 10.3, line 04 identifies the current window preparing to write the start-up information. Line 07 uses the Windows API function GetSystemMetrics. This function is available in MFC to

| Line | Code |
|------|------|
| 01 | \*Listing of StartUpDisplay #/ |
| 02 | void CFirstGestureView::StartUpDisplay() |
| 03 | { |
| 04 | CClientDC aDC(this); |
| 05 | CString Buffer; |
| 06 | int nInputs = 0; |
| 07 | nInputs = GetSystemMetrics(SM_MAXIMUMTOUCHES); |
| 08 | if (nInputs == 0) { |
| 09 | Buffer.Format(L"Start up info:"); |
| 10 | aDC.TextOut(25, 20, Buffer); |
| 11 | Buffer.Format(L"Touch input not available."); |
| 12 | aDC.TextOut(25, 40, Buffer); |
| 13 | } |
| 14 | if (nInputs > 0) { |
| 15 | Buffer.Format(L"Start up info:"); |
| 16 | aDC.TextOut(25, 20, Buffer); |
| 17 | Buffer.Format(L"Touch input available..."); |
| 18 | aDC.TextOut(25, 40, Buffer); |
| 19 | Buffer.Format(L"The screen will accept up to %d touch points.", nInputs); |
| 20 | aDC.TextOut(25, 60, Buffer); |
| 21 | } |
| 22 | m_ZoomMult = 1.; |
| 23 | } |