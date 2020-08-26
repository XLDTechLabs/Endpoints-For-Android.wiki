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
    implementation 'com.github.XLDTechLabs:Endpoints-For-Android:1.1.0'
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

## Linked wallet
> XLD.getInstance(Constants.KEY, Constants.SECRET, true /*development mode*/).linkWallet(appId, walletAddress, otp, partnerId, listener)

Link wallet, code reference [kotlin](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.1.2/sample/src/main/java/com/xload/endpointsample/HomeActivity.kt#L57-L120) [java](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.1.2/sample/src/main/java/com/xload/endpointsample/java/HomeActivity.java#L95-L154)

**Params**

1. `appId` - The app id of the user on your app
2. `walletAddress` - The wallet address of the user from XLoad app
3. `otp` - The otp of the user from XLoad app
4. `partnerId` - The partnerId of the user on your app. Once you link the `partner_id` to a `xld_user_id` that would be permanent
5. `listener` - The callback listener

**LinkedWallet**
1. `appId` - The app id pass
2. `otp`- The otp pass
3. `partnerUserId` - The partner user id pass
4. `linked` - New wallet status
5. `xldUserId` - This id is required to check wallet status

```kotlin
XLD.getInstance(Constants.KEY, Constants.SECRET, true).linkWallet(
                    appId = appId,
                    walletAddress = walletAddress,
                    otp = otp,
                    partnerUserId = partnerId,
                    listener = object : OnXLDListener<LinkedWallet> {
                        override fun loading(isLoading: Boolean) {
                        }

                        override fun error(error: String?) {
                            // handle error response
                        }

                        override fun success(result: LinkedWallet?) {
                            // handle wallet success response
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
                    appId,
                    walletAddress,
                    otp,
                    partnerId,
                    new OnXLDListener<LinkedWallet>() {
                        @Override
                        public void loading(boolean isLoading) {
                        }

                        @Override
                        public void error(@org.jetbrains.annotations.Nullable String error) {
                            // handle error response
                        }

                        @Override
                        public void success(@org.jetbrains.annotations.Nullable LinkedWallet result) {
                            // handle success response 
                        }
                    }
            );

```

</details><br>


## Get Coins Conversion
> XLD.getInstance(param_key, param_secret, isDevelopment).getConversion(appId, listener)

Get coins conversion to XLD, for code reference [kotlin](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.1.2/sample/src/main/java/com/xload/endpointsample/HomeActivity.kt#L161-L192) [java](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.1.2/sample/src/main/java/com/xload/endpointsample/java/HomeActivity.java#L199-L233)

** params **
- `appId` - The app id
- `listener` - The callback listener

```kotlin
 XLD.getInstance(
                Constants.KEY,
                Constants.SECRET,
                true
            ).getConversion(appId : OnXLDListener<Double> {
                override fun loading(isLoading: Boolean) {
                }

                override fun error(error: String?) {
                    // handle error response
                }

                override fun success(result: Double?) {
                    // show coin conversion
                }

            })
 
```

<details><summary><b>Java Sample</b></summary>

```java
XLD.getInstance(
                    Constants.KEY,
                    Constants.SECRET,
                    true
            ).getConversion(appId, new OnXLDListener<Double>() {
                @Override
                public void loading(boolean isLoading) {

                }

                @Override
                public void error(@org.jetbrains.annotations.Nullable String error) {
                    // handle error response
                }

                @Override
                public void success(@org.jetbrains.annotations.Nullable Double result) {
                    // show coin conversion
                }
            });
```
</details><br>

## Get wallet status
>  XLD.getInstance(param_key, param_secret, param_is_development).getWalletStatus(xldUserId, param_response_listener)

Get User wallet status, for code reference [kotlin](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.1.2/sample/src/main/java/com/xload/endpointsample/HomeActivity.kt#L125-L159) [java](https://github.com/XLDTechLabs/Endpoints-For-Android/blob/1.1.2/sample/src/main/java/com/xload/endpointsample/java/HomeActivity.java#L59-L197)

**Params**

1. `xldUserId` - The response from `linked wallet` above

**Response**

Wallet Status

1. `userId` - Your user id
2. `partnerUserId` - Your partner user id
3. `linked` - Determine is your wallet is already linked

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
                            // handle wallet status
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
                  ).getWalletStatus(xldUserId,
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




