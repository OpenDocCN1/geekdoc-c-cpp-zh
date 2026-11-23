```
urNotepad.GetValue(strNotepadCE + @"\\" + strOptions,
strScrollBars,
ref intTemp);
textInput.ScrollBars = (ScrollBars)intTemp;

// .TextAlign
intTemp = (int)HorizontalAlignment.Left;
urNotepad.GetValue(strNotepadCE + @"\\" + strOptions,
strTextAlign,
ref intTemp);
textInput.TextAlign = (HorizontalAlignment)intTemp;

// .WordWrap
boolTemp = true;
urNotepad.GetValue(strNotepadCE + @"\\" + strOptions,
strWordWrap,
ref boolTemp);
textInput.WordWrap = boolTemp;
}
```

The last selection that the user can make from the Settings menu is the Init Settings selection. The application handles this by deleting the registry key (which removes all its content, subkeys, and data) and then calling the Restore Settings handler. That handler, shown in Listing 5.20, restores default values for any missing settings. Because all the settings are now missing from the registry, a complete set of default values will be set. The code appears in Listing 5.21.

# LISTING 5.21: Initializing the Settings

```
private void mitemSettingsInit_Click(object sender,
EventArgs e)
{
    // Initialize the settings by deleting the
    // registry key where they are stored and
    // then restoring from the nonexistent
    // key to reinstate all default values.
    urNotepad.DeleteKey(strNotepadCE);
    mitemSettingsRestore_Click(this, EventArgs.Empty);
}
```

# 5.4 Conclusion

This chapter covered .NET Compact Framework programming to support two types of local storage: the file system and the registry.