# LISTING 4-1: Use of Geocoder

```
private static final int MAX_ADDRESSES = 30;
public void onLookupLocationClick(View view)
{
    if (Geocoder.isPresent())
    {
        EditText location =
        (EditText) findViewById(R.id.enterLocationValue);

        try
        {
            Geocoder geocoder = new Geocoder(this);
            List<Address> addressList =
            geocoder.getFromLocationName(location.getText().toString(),
            MAX_ADDRESSES);

            List<AddressWrapper> addressWrapperList =
            new ArrayList<AddressWrapper>();

            for (Address address : addressList)
            {
                addressWrapperList.add(new AddressWrapper(address));
            }

            ArrayAdapter<AddressWrapper> arrayAdapter =
            new ArrayAdapter<AddressWrapper>(this,
            android.R.layout.simple_list_item_single_choice,
            addressWrapperList);
            setListAdapter(arrayAdapter);
        }
        catch (IOException e)
        {
            Log.e(TAG, "Could not geocode address", e);

            new AlertDialog.Builder(this)
            .setMessage(R.string.geocodeErrorMessage)
            .setTitle(R.string.geocodeErrorTitle)
            .setPositiveButton(android.R.string.ok,
            new DialogInterface.OnClickListener()
            {
                @Override
                public void onClick(DialogInterface dialog, int which)
                {
                    dialog.dismiss();
                }
            }).show();
        }
    }
}
```