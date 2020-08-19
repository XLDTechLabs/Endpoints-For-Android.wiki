# Endpoint for Android Partner
> Before starting integration process kindly contact <link of xload team here> to get the key and secret that will used in this integration.

## How to include

```gradle
repositories {
    maven {
        url "https://jitpack.io"
    }
}
```

And add the library to your module **build.gradle**:

**AndroidX**

```gradle
dependencies {
    implementation 'com.github.endpointforandroid:version'
}
```  

Don't forget to add permission to your **manifest file**
```
<manifest
 ...>
       <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
       <uses-permission android:name="android.permission.INTERNET" />

       <application
             .... />
</manifest>
```

## Usage

### Initialize XLD instance to get user deviceId from XLoad App
Please make sure that you asked **storage** permission to user kindly refer to [sample app](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/LoginActivity.kt) for more information.

[code sample](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/LoginActivity.kt#L77-L87)
```kotlin
XLD.getInstance().init(this, object: OnXLDConnectionListener {
       override fun onConnectionError(error: XLDError) {
            // handle error
       }

       override fun onConnectionSuccess(key: String) {
           // device id key from xload app
       }
})
```

[sample code](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/java/LoginActivity.java#L81-L91)
<details><summary><b>Java Sample</b></summary>

```java
XLD.getInstance().init(this, new OnXLDConnectionListener() {
       @Override
       public void onConnectionError(@NotNull XLDError error) {
            // handle error
       }

       @Override
       public void onConnectionSuccess(@NotNull String key) {
            // ...
       }
});
```
</details><br>

## XLDError 
This is a constant response when user has no storage permission, xload app is not install or user not login to xload app, for integration details kindly look for [kotlin sample](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/LoginActivity.kt#L101-L114) or [java sample](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/java/LoginActivity.java#L116-L124)
1. XLDError.NoReadPermission -> user has no storage permission
2. XLDError.XLoadNotInstall  -> user has no XLoad app
3. XLDError.XLoadAppNotLogin -> user has Xload app but not login
4. XLDError.UnknownError     -> handle unknown error like no internet connection or no response from our backend
```

