# LISTING 7-9 (continued)

```
```java
sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
        RATE);
    }

    else if (selectedSensorId == R.id.gravityMagnetometer)
    {
        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
                RATE);

        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
                RATE);
    }

    else if (selectedSensorId == R.id.gravitySensor)
    {
        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
                RATE);
    }

    else
    {
        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR),
                RATE);
    }

    // Update the label with the currently selected sensor
    RadioButton selectedSensorRadioButton =
            (RadioButton) findViewById(selectedSensorId);
    selectedSensorValue.setText(selectedSensorRadioButton.getText());
}

public void onSensorSelectorClick(View view)
{
    updateSelectedSensor();
}

public void onTtsNotificationsToggleButtonClicked(View view)
{
    ttsNotifications = ((ToggleButton) view).isChecked();
    preferences.edit()
            .putBoolean(TTS_NOTIFICATION_PREFERENCES_KEY, ttsNotifications)
            .commit();
}

@Override
public void onCnSuccessfulInit(TextToSpeech tts)
{
    super.onSuccessfulInit(tts);
    this.tts = tts;
}
```
```