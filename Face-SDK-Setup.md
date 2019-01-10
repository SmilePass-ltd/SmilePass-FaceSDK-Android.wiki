# Get Started
[ ![Latest Version](https://api.bintray.com/packages/smilepass-ltd/maven/com.smilepass.mobilesdk%3Afacesdk/images/download.svg) ](https://bintray.com/smilepass-ltd/maven/com.smilepass.mobilesdk%3Afacesdk/_latestVersion)

This guide is a quick start to add SmilePass Face SDK to an Android app. Android Studio is the recommended development environment for building an app with the SmilePass Face SDK for Android.


## Prerequisites

### SmilePass API key
Your application needs an API key to access the features of SmilePass Face SDK. You can use it with any of your applications that use SmilePass Mobile SDKs and Cloud APIs. It supports an unlimited number of users.
To get an API key, [Contact SmilePass](https://smile-pass.com/contact).


## Add Face SDK to your app

### Step 1. Add Face SDK dependency
Add SmilePass Face SDK to your project. To do this, add the following dependency in your app level build.gradle file-
```gradle
implementation 'com.smilepass.mobilesdk:facesdk:{latest-version}'
```

The latest version can be found at the top of this file.
You can find all versions directly from [Bintray](https://bintray.com/smilepass-ltd/maven/com.smilepass.mobilesdk%3Afacesdk).

If gradle is unable to resolve library, please add repositories section in build.gradle-
```gradle
repositories {
    maven {
        url  "https://dl.bintray.com/smilepass-ltd/maven"
    }
}
```
### Step 2. Add permission
Add `android.permission.INTERNET` permission in your application's `AndroidManifest.xml`.

### Step 3. Add meta-data tag
Add following meta-data tag inside `<application></application>` tag of your application's `AndroidManifest.xml`-
```xml
<meta-data
    android:name="com.google.android.gms.vision.DEPENDENCIES"
    android:value="face" />
```

***
You are all set to use face detection and liveness features of the SmilePass Face SDK. 

For detailed information on how to configure different options in the
SmilePass Face SDK, read [SmilePass Tutorial](https://github.com/SmilePass-ltd/SmilePass-FaceSDK-Android/wiki/Face-SDK-Tutorials).

If you face any problem in integrating SmilePass Face SDK in your app, read [Troubleshooting](https://github.com/SmilePass-ltd/SmilePass-FaceSDK-Android/wiki/Troubleshooting).