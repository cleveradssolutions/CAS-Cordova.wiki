After adding [Optimal Ads solution](Android-Optimal-Ads-solution) or [Families Ads solution](Android-Families-Ads-solution) you need to configure your project.

## Configure platform 
In your open command line, navigate to Your Project directory   
`cd your_project_path` and type command:   

`cordova platform add android`   
   
## Configure AdMob AppId and add own settings file
1. Follow the [link](http://psvpromo.psvgamestudio.com/cas-settings.php) to download a **cas_settings[own_id].json** file and drop into the `platforms/Android/CordovaLib/src/res/raw/` folder of your project.   
> ⚠️ `[own_id]` is not an identifier of the manager. You enter a manager ID to download settings file.
   
2. Add AdMob App ID to your app's **AndroidManifest.xml (platforms/android/app/src/main/AndroidManifest.xm)** file by editing a `<meta-data>` tag with name `com.google.android.gms.ads.APPLICATION_ID`, as shown below.  
For `android:value` insert AdMob App ID in quotes, as shown below.
```xml
<manifest>
  <application>
    ...
    <!-- Sample AdMob App ID: ca-app-pub-3940256099942544~3347511713 -->
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>
  </application>
</manifest>
```
**Note:** If you haven't created an CAS account and registered an app yet, now's a great time to do so. In a real app, it is important that you use your actual AdMob app ID, not the one listed above. If you're just looking to experiment with the SDK in a Hello World app, though, you can use the sample App ID shown above.   
   
## Update AndroidManifest permissions
Add the following permissions to your `platforms/android/app/src/main/AndroidManifest.xml` file inside the `<manifest>` tag but outside the `<application>` tag:
```xml
<manifest>
 <uses-permission android:name="android.permission.INTERNET" />
 <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
 <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
</manifest>
```
### Optional permissions
`VIBRATE` permission is used for certain ads that vibrate during play. This is a normal level permission, so this permission just needs to be defined in the manifest to enable this ad feature.
```xml
<manifest>
 <uses-permission android:name="android.permission.VIBRATE" />
</manifest>
```
`ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` permissions is not a mandatory permission, however, including it will enable accurate ad targeting.
```xml
<manifest>
 <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
 <!-- OR -->
 <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
</manifest>
```
`WRITE_EXTERNAL_STORAGE` permission is used for certain ads that allow the user to save a screenshot to their phone. 
Note that with this permission on devices running Android 6.0 (API 23) or higher, this permission must be requested from the user. 
See [Requesting Permissions](https://developer.android.com/training/permissions/requesting) for more details. 
```xml
<manifest>
 <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
</manifest>
```
### Included permissions in SDK
Sometimes permissions are included in the partner SDK’s internal AndroidManifest.  
To remove a specific embedded permission (for example, ACCESS_COARSE_LOCATION), add the following tag to your top level AndroidManifest during integration:
```xml
<manifest>
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove" />
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:node="remove"/>
</manifest>
```

***
> **What’s Next?**  
> 
> Integrate mediation SDK to the dependencies section of your application:
> - [Optimal Ads solution](Optimal-Ads-solution)
> - [Families Ads solution](Families-Ads-solution)