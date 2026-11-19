# Table 4.7 Listing of WriteToScreen from KeyStrikeMvView.cpp

```
01 /* This is the WriteToScreen function */
02 void CKeyStrikeMvView::WriteToScreen()
03 {
04     CClientDC dC(this);
05     CString Buffer, BufferSpaces;
06     Buffer.Format(L"Strike a key...");
07     dC.TextOut(50,60,Buffer);
08     if (m_KeyStruck != 0)
09     {
10         BufferSpaces.Format(L" ");
11         dC.TextOut(100,100,BufferSpaces);
12         dC.TextOut(100,140,BufferSpaces);
13         dC.TextOut(100,180,BufferSpaces);
14         Buffer.Format(L"The character is: %c", m_KeyStruck);
15         dC.TextOut(100,100,Buffer);
16         Buffer.Format(L"The ASCII code is: %d", m_KeyStruck);
17         dC.TextOut(100,140,Buffer);
18         if (m_KeyStruck == 'A') {
19             Buffer.Format (L"HEY! - you've entered an \\A\");
20             dC.TextOut(100,180,Buffer);
21         }
22         if (m_KeyStruck == 67) {
23             Buffer.Format (L"GEE! - you've entered a \\C\");
24             AfxMessageBox(Buffer, MB_OK);
25         }
26     }
27 }
```

# 4.5 Using the Document Class for Storing the “Key”

In Section 4.3 we used the example program KeyStrike to take in keystrokes and output both their character and ASCII representations. In Section 4.4 we discussed a windowing display problem with KeyStrike that required better storage of our KeyStrike variable. We then introduced the example program KeyStrikeMv and made m_KeyStruck a member variable of the view class. This change made m_KeyStruck available to be updated or used anywhere in the view class and provided a solution for the windowing display problem. The m_KeyStruck variable is just a single piece of data that we have been using only for