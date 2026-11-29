the method. However, you need to be careful when porting your code from one environment to the other because of these differences. You'll begin by defining the same series of member variables that we defined for the MFC version of the control, as shown Listing 6-10.

# Listing 6-10

```
// Member variables for maintaining property state.
long m_ModalResult;
VARIANT_BOOL m_OnOff;
long m_StdButtonType;
```

Once you have some variables to use, you can add the code required to make the Get/Put methods work, as shown in Listing 6-11. While the methodology of this code should look familiar, you should also see some definite differences between this code and the MFC version.

# Listing 6-11

```
STDMETHODIMP CPButton2Ctrl::get_ModalResult(LONG* pVal)
{
    // Return the stored value.
    *pVal = m_ModalResult;

    // Return a non-error message
    return S_OK;
}

STDMETHODIMP CPButton2Ctrl::put_ModalResult(LONG newVal)
{
    // Set the ModalResult value.
    m_ModalResult = newVal;

    // Register the update
    SetDirty(true);
    FireViewChange();

    // Return a non-error message
    return S_OK;
}

STDMETHODIMP CPButton2Ctrl::get_OnOff(VARIANT_BOOL* pVal)
{
```