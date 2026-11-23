```
<item5</item>
<item>10</item>
<item>15</item>
<item>60</item>
</array>
</resources>
```

# 4. Create the Preferences Activity.

Override onCreate to inflate the layout you created in Step 2, and get references to the checkbox and both the spinner controls. Then make a call to the populateSpinners stub:

```
package com.paad.earthquake;

import android.app.Activity;
import android.content.SharedPreferences;
import android.content.SharedPreferences.Editor;
import android.os.Bundle;
import android.view.View;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.CheckBox;
import android.widget.Spinner;

public class Preferences extends Activity {
  CheckBox autoUpdate;
  Spinner updateFreqSpinner;
  Spinner magnitudeSpinner;

  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.preferences);

    updateFreqSpinner = (Spinner) findViewById(R.id.spinner_update_freq);
    magnitudeSpinner = (Spinner) findViewById(R.id.spinner_quake_mag);
    autoUpdate = (CheckBox) findViewById(R.id.checkbox_auto_update);

    populateSpinners();
  }

  private void populateSpinners() {
  }
```

# 5. Fill in the populateSpinners method, using Array Adapters to bind each spinner to its corresponding array:

```
private void populateSpinners() {
  // Populate the update frequency spinner
  ArrayAdapter<CharSequence> fAdapter;
  fAdapter = ArrayAdapter.createFromResource(this, R.array.update_freq_options,
      android.R.layout.simple_spinner_item);
  int spinner_dd_item = android.R.layout.simple_spinner_dropdown_item;
  fAdapter.setDropDownViewResource(spinner_dd_item);
  updateFreqSpinner.setAdapter(fAdapter);
```