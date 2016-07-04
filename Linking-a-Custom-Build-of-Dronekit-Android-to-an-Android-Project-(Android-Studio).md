1. Build your modified version of Dronekit-Android `Build > Rebuild Project`. Make sure that your version name is different than the original dronekit.
(If this fails you may want to try doing a clean build `Build > Clean Project`)
[[images/linking a custom ClientLib step 1.jpg]]  
2. After you have rebuilt your project copy the `dronekit-android.x.x.x.aar` file located in your `build/outputs/aar` folder.  
[[images/linking a custom ClientLib step 2.jpg]]  
3. Next paste `dronekit-android.x.x.x.aar` from the outputs folder of Dronekit-Android to the `libs` folder of the Android project you want to use it with.  
[[images/linking a custom ClientLib step 3.jpg]]  
4. Open the `build.gradle` file located in your Android and add the line `compile(name:'dronekit-android.x.x.x', ext:'aar')` to your list of dependencies and delete any previous Dronekit-Android dependencies (ie. `compile dronekit-android:x.x.x`).  
[[images/linking a custom ClientLib step 4.jpg]]  
5. Finally when Android Studio prompts you click the `Sync Now` button. Now you can use your custom version of Dronekit-Android.
[[images/linking a custom ClientLib step 5.jpg]]
