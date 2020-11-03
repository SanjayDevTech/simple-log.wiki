# Getting Started

### Step - 1
#### Initialise Simple log at application level
- Create a Application class (eg. SampleApplication.java)
```java
package com.sanjay.example.log;
import android.app.Application;

public class SampleApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
    }
}
```
- Enable log from Cout class (Add below code after super.onCreate();)
```java
if (BuildConfig.DEBUG) {
    Cout.init(true);
}
```
- Declare this class in Manifest
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.sanjay.example.log">
<!-- Here. Note: android:name in application tag -->
    <application
        android:name=".SampleApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name".......>
    </application>
</manifest>
```

### Step - 2
#### Using in code
You can use Cout class as Log class

For example, instead of
```java
Log.d(TAG, "Logged using Log class");
```
use
```java
Cout.d("Logged using Cout class");
```

- Main difference is you can ignore TAG, it will be identified automatically.