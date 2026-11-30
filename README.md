# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by: Rajamanikandan R 
*/
```

### MainActivity.java:
```
package com.example.proximitysensorapp;

import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Build;
import android.os.Bundle;
import android.os.VibrationEffect;
import android.os.Vibrator;
import android.widget.TextView;
import android.widget.Toast;
import androidx.activity.ComponentActivity;

import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;

public class MainActivity extends ComponentActivity implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private TextView tvStatus;
    private TextView tvSpecs;
    private TextView tvLog;
    private Vibrator vibrator;
    private final StringBuilder eventLog = new StringBuilder();
    private final SimpleDateFormat timeFormat = new SimpleDateFormat("HH:mm:ss", Locale.getDefault());

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);
        tvSpecs = findViewById(R.id.tvSpecs);
        tvLog = findViewById(R.id.tvLog);
        vibrator = (Vibrator) getSystemService(Context.VIBRATOR_SERVICE);

        // Get the SensorManager service
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);

        // Get the proximity sensor (default)
        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }

        // Check if the device has a proximity sensor
        if (proximitySensor == null) {
            tvStatus.setText("No Proximity Sensor");
            tvSpecs.setText("This device has NO physical proximity sensor.");
            Toast.makeText(this, "No proximity sensor found", Toast.LENGTH_LONG).show();
        } else {
            tvStatus.setText("READY");
            String specs = String.format(Locale.getDefault(),
                    "Name: %s\nVendor: %s\nVersion: %d\nMax Range: %.1f cm\nResolution: %.2f cm",
                    proximitySensor.getName(),
                    proximitySensor.getVendor(),
                    proximitySensor.getVersion(),
                    proximitySensor.getMaximumRange(),
                    proximitySensor.getResolution());
            tvSpecs.setText(specs);
            appendLog("Sensor initialized.");
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (proximitySensor != null) {
            sensorManager.registerListener(this, proximitySensor, SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        if (proximitySensor != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {
            float distance = event.values[0];
            float maxRange = proximitySensor.getMaximumRange();
            String timeStr = timeFormat.format(new Date());

            // Handle floating-point precision where sensor reports slightly above maxRange (e.g. 5.000025 cm) when far
            boolean isNear = distance < (maxRange - 0.1f);
            if (maxRange <= 0) {
                isNear = distance < 1.0f;
            }

            if (isNear) {
                // Near
                tvStatus.setText("NEAR\nDistance: " + distance + " cm");
                getWindow().getDecorView().setBackgroundColor(getResources().getColor(android.R.color.holo_red_dark, null));
                appendLog("[" + timeStr + "] NEAR (" + distance + " cm)");
                triggerVibration();
            } else {
                // Far
                tvStatus.setText("FAR\nDistance: " + distance + " cm");
                getWindow().getDecorView().setBackgroundColor(getResources().getColor(android.R.color.holo_green_dark, null));
                appendLog("[" + timeStr + "] FAR (" + distance + " cm)");
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Not needed for this app, but required by the interface
    }

    private void appendLog(String message) {
        eventLog.insert(0, message + "\n");
        tvLog.setText(eventLog.toString());
    }

    private void triggerVibration() {
        if (vibrator != null) {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                vibrator.vibrate(VibrationEffect.createOneShot(60, VibrationEffect.DEFAULT_AMPLITUDE));
            } else {
                vibrator.vibrate(60);
            }
        }
    }
}

```
### activity_main.xml:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center_horizontal"
    android:orientation="vertical"
    android:padding="20dp">

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:text="Proximity Sensor Status"
        android:textColor="@android:color/white"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginTop="24dp"
        android:layout_marginBottom="16dp" />

    <TextView
        android:id="@+id/tvSpecs"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="#33000000"
        android:padding="12dp"
        android:textColor="@android:color/white"
        android:textSize="14sp"
        android:text="Sensor Specs: Loading..."
        android:layout_marginBottom="16dp" />

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Recent Event Log:"
        android:textColor="@android:color/white"
        android:textSize="16sp"
        android:textStyle="bold"
        android:layout_marginBottom="8dp" />

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:background="#22000000"
        android:padding="8dp">

        <TextView
            android:id="@+id/tvLog"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textColor="@android:color/white"
            android:textSize="13sp"
            android:text="No events yet.\n" />
    </ScrollView>

</LinearLayout>
```

## OUTPUT


<img width="303" height="632" alt="Screenshot 2026-11-30 160239" src="https://github.com/user-attachments/assets/8d660f47-069e-42c2-b311-a4b3f523fe88" />

<br>

<img width="720" height="1600" alt="WhatsApp Image 2026-11-30 at 4 04 23 PM" src="https://github.com/user-attachments/assets/44769154-88b1-4b0b-a8b0-f10fb30aab26" />

<br>

<img width="720" height="1600" alt="WhatsApp Image 2026-11-30 at 4 09 38 PM" src="https://github.com/user-attachments/assets/3498922e-7f03-47ec-86db-32f6c1474546" />


## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
