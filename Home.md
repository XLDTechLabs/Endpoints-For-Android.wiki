# Endpoint for Android Partner
> Before starting integration process kindly contact <link of xload team here> to get the key and secret that will used in this integration.

## How to include

```gradle
allprojects {
     repositories {
         maven {
             url "https://jitpack.io"
         }
     }
}
```

And add the library to your module **build.gradle**:

**AndroidX**

```gradle
dependencies {
    implementation 'com.github.XLDTechLabs:Endpoints-For-Android:1.0.0'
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
XLD.getInstance(true/* isDevelopment */).init(this, object: OnXLDConnectionListener {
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
XLD.getInstance(true /* isDevelopment */).init(this, new OnXLDConnectionListener() {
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

## XLD Error 
This is a constant response when user has no storage permission, xload app is not install or user not login to xload app, for integration details kindly look for [kotlin sample](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/LoginActivity.kt#L101-L114) or [java sample](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/java/LoginActivity.java#L116-L124)
1. XLDError.NoReadPermission -> user has no storage permission
2. XLDError.XLoadNotInstall  -> user has no XLoad app
3. XLDError.XLoadAppNotLogin -> user has Xload app but not login
4. XLDError.UnknownError     -> handle unknown error like no internet connection or no response from our backend


## Get User Key
>  XLD.getInstance(param_key, param_secret, param_is_development).start(param_user_device_id, param_app_package_name, param_response_listener)

Get the `UserKey` to _get your wallet balance_, _check account status_ and _link wallet_, for code reference: [kotlin](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/HomeActivity.kt#L34-L52) [java](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/java/HomeActivity.java#L70-L90)

**Params:**

1. param_key and param_secret - You can get this access key and secret to **XLoad Partner Dashboard**, kindly contact <email or link> to get the access keys
2. param_is_development - default is **true**, don't forgot to turn this value to **false** when you release your app to google play 
3. param_user_device_id - User device id is that ID that you get from previous step above
4. param_app_package_name - Is your app package name (ex: com.company.androi )
5. param_response_listener - The callback listener 

```kotlin
XLD.getInstance(
            key = Constants.KEY,
            secret = Constants.SECRET,
            isDevelopment = true, /** true by default, make sure to change this to false on production build */   
).start(userDeviceId, Constants.SUPER_SPIN_APP_ID, object: OnXLDStartListener {
        override fun loading(isLoading: Boolean) {
                // handle loading, you can ignore this if you want
        }

        override fun error(error: String?) {
                // handle error response
        }

       override fun success(key: String) {
                // please save this key somewhere      
        }
})
```

<details><summary><b>Java Sample</b></summary>

```java
 XLD.getInstance(
                Constants.KEY,
                Constants.SECRET,
                true /*development mode*/
        ).start(uniqueId, Constants.SUPER_SPIN_APP_ID, new OnXLDStartListener() {
            @Override
            public void loading(boolean isLoading) {
                // loading, you can handle this on your own
            }

            @Override
            public void error(@org.jetbrains.annotations.Nullable String error) {
                // handle error response
            }

            @Override
            public void success(@NotNull String key) {
                // save the key somewhere
            }
});
```
</details><br>

## Get Coins Conversion
> XLD.getInstance(param_key, param_secret, isDevelopment).getConversion(param_app_package_name, param_response_listener)

Get coins conversion to XLD, for code reference [kotlin](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/HomeActivity.kt#L71-L90) [java](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/java/HomeActivity.java#L106-L127)

```kotlin
 XLD.getInstance(
                Constants.KEY,
                Constants.SECRET,
                true
            ).getConversion(Constants.SUPER_SPIN_APP_ID, object : OnXLDListener<Double> {
                override fun loading(isLoading: Boolean) {
                    // handle loading (optional
                }

                override fun error(error: String?) {
                    // handle error response
                }

                override fun success(result: Double?) {
                    // show coin conversion to XLD
                }

            })
 
```

<details><summary><b>Java Sample</b></summary>

```java
XLD.getInstance(
                Constants.KEY,
                Constants.SECRET,
                true
       ).getConversion(Constants.SUPER_SPIN_APP_ID, new OnXLDListener<Double>() {
             @Override
             public void loading(boolean isLoading) {
                   // handle loading (optional)
             }

             @Override
             public void error(@org.jetbrains.annotations.Nullable String error) {
                    // handle error response
             }

              @Override
              public void success(@org.jetbrains.annotations.Nullable Double result) {
                    // show coin conversion to XLD
              }
        });
```
</details><br>

## Get wallet status
>  XLD.getInstance(param_key, param_secret, param_is_development).getWalletStatus(param_user_key, param_response_listener)

Get User wallet status, for code reference [kotlin](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/HomeActivity.kt#L97-L118) [java](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/java/HomeActivity.java#L34-L161)

**Params**

1. param_user_key is the success response from **Get User Key** above

**Response**

Wallet Status

1. userId - Your user id
2. partnerUserId - Your partner user id
3. linked - Determine is your wallet is already linked

```kotlin
 XLD.getInstance(
            Constants.KEY, 
            Constants.SECRET
      ).getWalletStatus(xldUserId, object : OnXLDListener<WalletStatus> {
                        override fun loading(isLoading: Boolean) {
                           // ...
                        }

                        override fun error(error: String?) {
                           // ...
                        }

                        override fun success(result: WalletStatus?) {
                            // check if wallet is linked
                        }

                    }
                )
```

<details><summary><b>Java Sample</b></summary>

```java
XLD.getInstance(
             Constants.KEY, 
             Constants.SECRET, 
             true /*development mode*/
                  ).getWalletStatus(userKey,
                        new OnXLDListener<WalletStatus>() {
                            @Override
                            public void loading(boolean isLoading) {
                                // ...
                            }

                            @Override
                            public void error(@org.jetbrains.annotations.Nullable String error) {
                                // handle error
                            }

                            @Override
                            public void success(@org.jetbrains.annotations.Nullable WalletStatus result) {
                                // handle wallet status
                            }
                        }
                );
```
</details><br>

## Linked wallet
> XLD.getInstance(Constants.KEY, Constants.SECRET, true /*development mode*/).linkWallet(param_user_key, param_wallet_address, param_otp, param_partnerId, param_response_listener)

Link wallet, code reference [kotlin](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/HomeActivity.kt#L152-L174) [java](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.0.0/sample/src/main/java/com/xload/endpointsample/java/HomeActivity.java#L184-L211)

**Params**

1. param_user_key - The user key from previous step above
2. param_wallet_address - Your wallet address
3. param_otp - Your one time password
4. param_partner_id - Your partner id
5. param_response_listener - Return **LinkedWallet** object

**LinkedWallet**
1. xldUserId - The user id pass
2. xldWalletAddress - The wallet address pass
3. xldOtp - The otp pass
4. partnerUserId - The partner user id pass
5. linked - New wallet status

```kotlin
XLD.getInstance(Constants.KEY, Constants.SECRET).linkWallet(
                    xldUserId = xldUserId,
                    xldWalletAddress = walletAddress,
                    xldOtp = otp,
                    partnerUserId = partnerId,
                    listener = object : OnXLDListener<LinkedWallet> {
                        override fun loading(isLoading: Boolean) {
                            // ...
                        }

                        override fun error(error: String?) {
                           // handle error response
                        }

                        override fun success(result: LinkedWallet?) {
                            // wallet new status
                        }

                    }
                )

```

<details><summary><b>Java Sample</b></summary>

```java
XLD.getInstance(
                    Constants.KEY,
                    Constants.SECRET,
                    true /*development mode*/
            ).linkWallet(
                    userKey,
                    walletAddress,
                    otp,
                    partnerId,
                    new OnXLDListener<LinkedWallet>() {
                        @Override
                        public void loading(boolean isLoading) {
                            // ...
                        }

                        @Override
                        public void error(@org.jetbrains.annotations.Nullable String error) {
                            // handle error
                        }

                        @Override
                        public void success(@org.jetbrains.annotations.Nullable LinkedWallet result) {
                            // handle new wallet status
                        }
                    }
            );
```
</details><br>


