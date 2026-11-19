(Continued)

```
```java
Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
getSupportActionBar(toolbar);
getSupportActionBar().setDisplayHomeAsUpEnabled(true);
VeggieGardenWebViewFragment details = new VeggieGardenWebViewFragment();
details.setArguments(getIntent().getExtras());

FragmentManager fm = getFragmentManager();
FragmentTransaction ft = fm.beginTransaction();
ft.replace(R.id.list, details);
ft.commit();
}
}

@Override
public boolean onOptionsItemSelected(MenuItem item) {
    if (item.getItemId() == android.R.id.home) {
        onBackPressed();
        return true;
    }

    return super.onOptionsItemSelected(item);
}
}```
```

Here, we check that we're in the appropriate orientation to be using this Activity. Then we create an instance of the VeggieGardenWebViewFragment and programmatically add it to the Activity, generating its user interface at runtime by replacing the R.id.list view, which is the root view of any Activity class. That's all that's needed to implement this simple sample application with Fragment components while including the Toolbar component as an ActionBar.

# Using the Android Support Library Package

Fragments are so important to the future of the Android platform that the Android team provided a compatibility library so that developers can update their legacy applications as far back as Android 1.6, if they so choose. This library was originally called the Compatibility Package and is now called the Android Support Library package.