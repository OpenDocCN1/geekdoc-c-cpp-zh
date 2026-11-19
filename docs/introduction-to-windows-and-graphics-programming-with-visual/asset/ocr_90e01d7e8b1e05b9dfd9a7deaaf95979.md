![](bbox=[0.112, 0.132, 0.905, 0.475])

# Figure 4.15 Adding WriteToScreen with the KeyStruck Argument

Member Function window as shown in Figure 4.15. Notice that the character variable added to the parameter list has been given the local name KeyStroke. From this information and from Table 4.9 you can see that the WriteToScreen function now obtains its keystroke information from the newly established document class member variable. This happens as the pDoc->m_Savekey variable is passed into WriteToScreen as an argument. Other than this, WriteToScreen performs the same display operations as before.

The last piece of program revision needed to adapt to the use of document class storage can be seen in the listing of the OnKeyDown function shown in Table 4.10. The homemade code added to the function begins by identifying the active document in line 05. Line 06 then uses the document pointer to set the document variable m_Savekey to the value of the key pressed. Line 07 uses an MFC CDocument class