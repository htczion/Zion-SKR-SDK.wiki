# Zion-SKR-SDK
Integration guide for using Zion Vault's Social Key Recovery feature in your wallet app.  

# 1. Introduction
Zion-SKR-SDK (Zion Social Key Recovery SDK) is an Android SDK that provides a way to back up and recover your wallet from user's social connections. We use Shamir's Secret Sharing algorithm to split the partial seeds and it is integrated into TrustZone and can be used via [ZKMA](https://github.com/htczion/ZKMA). User who wants to use SKR can invite at most 5 of their friends to be the trusted contacts to help back up their wallet. The trusted contacts list will be stored on user's Google Drive or Microsoft OneDrive. When user needs to restore their wallet, they can find 3 of their trusted contacts to help recover the wallet.  

# 2. Environment Setup
Zion-SKR-SDK is packaged as an AAR file that can be imported to your Android app project easily.  

## 2.1 Put Zion-SKR-SDK.AAR to lib folder
Copy the .AAR file to your APP project lib path  
```
<Project Name>\app\libs\ZionSkrSdk-release.aar
```

## 2.2 Config and sync your build.gradle
```
dependencies {  
	...
	implementation(name: 'ZionSkrSdk-release', ext: 'aar')  
	...
}
```
## 2.3 Other required dependencies
```java
implementation 'com.android.support:appcompat-v7:28.0.0'
implementation 'com.android.support:customtabs:28.0.0'
implementation 'com.android.support:support-v4:28.0.0'
implementation 'com.android.support.constraint:constraint-layout:1.1.3'
implementation 'com.android.support:recyclerview-v7:28.0.0'
// android.support.design.widget.AppBarLayout
implementation 'com.android.support:design:28.0.0'

// WorkManager (Android architecture components),
// https://developer.android.com/reference/androidx/work/WorkManager
implementation('android.arch.work:work-runtime:1.0.1') {
    // com.google.guava is already added in Google Drive API dependencies
    // and we test fine in this version (guava-jdk5)
    exclude group: 'com.google.guava', module: 'listenablefuture'
}

// Apache Commons IO, https://github.com/apache/commons-io
implementation 'commons-io:commons-io:2.4'

// Gson, https://github.com/google/gson
implementation 'com.google.code.gson:gson:2.8.5'

// Room (Android architecture components),
// https://developer.android.com/training/data-storage/room/index.html
implementation 'android.arch.persistence.room:runtime:1.1.1'
annotationProcessor 'android.arch.persistence.room:compiler:1.1.1'
testImplementation 'android.arch.persistence.room:testing:1.1.1'

// Google Sign-In, https://developers.google.com/identity/
implementation 'com.google.android.gms:play-services-auth:16.0.0'

// Google FCM, https://firebase.google.com/
implementation 'com.google.firebase:firebase-core:16.0.9'
implementation 'com.google.firebase:firebase-dynamic-links:17.0.0'
implementation 'com.google.firebase:firebase-messaging:18.0.0'
implementation 'com.google.firebase:firebase-database:17.0.0'

// Retrofit, https://github.com/square/retrofit
implementation 'com.squareup.retrofit2:retrofit:2.5.0'
implementation 'com.squareup.retrofit2:converter-gson:2.5.0'
implementation 'com.squareup.retrofit2:converter-scalars:2.5.0'
implementation 'com.squareup.okhttp3:okhttp:3.11.0'

// SafetyNet, https://developer.android.com/training/safetynet
implementation 'com.google.android.gms:play-services-safetynet:16.0.0'

// RootBeer, https://github.com/scottyab/rootbeer
implementation 'com.scottyab:rootbeer-lib:0.0.7'

// HTC Wallet SDK, https://github.com/htczion/ZKMA
implementation(name: 'ZKMA-release', ext: 'aar')

// Google Drive API, https://developers.google.com/drive/
implementation 'com.google.apis:google-api-services-drive:v3-rev71-1.22.0'
implementation 'com.google.http-client:google-http-client-gson:1.22.0'
implementation 'com.google.api-client:google-api-client-android:1.23.0'

// Microsoft Graph SDK, https://github.com/microsoftgraph/msgraph-sdk-android
implementation 'com.microsoft.graph:msgraph-sdk-android:1.3.2'
implementation 'com.microsoft.identity.client:msal:0.1.3'
```
# 3. Getting Started with SKR
The ways to launch backup and recovery procedures will be introduced in this chapter. Also, there are other APIs to be provided for further usage.
## 3.1 Initialize SDK via ZionSkrSdkManager
### 3.1.1 ZionSkrSdkManager
A manager to help developer's wallet app interact with  Zion-SKR-SDK.
### 3.1.2 Implement adapters
Zion-SKR-SDK defines some adapters to bridge the data from app side to  sdk side. Developers need to implement these adapters to work with Zion-SKR-SDK.  

| Adapter | Description | Methods | Condition |
| ----- | ----- | ----- | :-----: |
| WalletAdapter | To help Zion-SKR-SDK get the unique id registered by using [ZKMA](https://github.com/htczion/ZKMA/wiki#35-register-your-wallet).  | getUniqueId  | Mandatory  |
| ApiKeyAdapter  | To help Zion-SKR-SDK get the API keys.  | getGoogleApiKey<br>getGoogleClientId<br>getGoogleClientSecret<br>getTZApiKeyStage<br>getTZApiKeyProduction<br>getAesKey<br>getSafetyNetApiKeyStage<br>getSafetyNetApiKeyProduction  | Mandatory |
| EntryActivityAdapter  | Developer can assign their expected entry activity to Zion-SKR-SDK. | getEntryActivityClass  | optional  |  

<p align="center">
Table 1. Description of adapters  
</p>
  
  
Example of adapter implementation:
```java
WalletAdapter walletAdapter = new WalletAdapter() {  
  @Override  
  public long getUniqueId(@NonNull Context context) {  
        Objects.requireNonNull(context, "context is null");  
  
 return mUniqueId;  
  }  
};
```  

#### 3.1.2.1 SafetyNet API Key
[SafetyNet Attestation API](https://developer.android.com/training/safetynet/attestation) is used to verify the connection between the app and the server. Developers need to add an API Key to [Google console](https://console.cloud.google.com/apis) and enable the **Android Device Verification API**.

  
### 3.1.3 Initialize SDK using ZionSkrSdkManager.Params
After implementing the adapters, creating a ZionSkrSdkManager.Params then initializing the SDK.  
```java
ZionSkrSdkManager.Params params =   
        new ZionSkrSdkManager.Params(context)  
                .setWalletAdapter(walletAdapter)  
                .setApiKeyAdapter(apiKeyAdapter);  
  
// Init ZionSkrSdkManager  
ZionSkrSdkManager.init(params);
```  

Note: SDK initialization is recommended to implement in Application.java of developer's app.  

## 3.2 Start the backup procedure
Developers can easily start the backup procedure by acquiring the ZionSkrSdkManager instance:  
```java
ZionSkrSdkManager mZionSkrSdkManager = ZionSkrSdkManager.getInstance();  
```  
then calling:  
```java
mZionSkrSdkManager.startSkrBackup(this);
```  
The social key recovery introduction page will show up when entering the backup procedure for the first time (Figure 1). The wallet owners can push the setup button to the next page and choose their account for storing the backup data. After that, they can share the invitation link to their trusted friends to help back up the wallet.  
  
<figure class="third">
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60415989-5110aa80-9c0f-11e9-9ba5-a8992e7b35a1.png" width="320"/>  
<img src="https://user-images.githubusercontent.com/21156334/60416101-90d79200-9c0f-11e9-822b-096971a9b2d7.png" width="320"/>  
<img src="https://user-images.githubusercontent.com/21156334/60416148-abaa0680-9c0f-11e9-8cae-ae3efd8cf856.png" width="320"/>  
</p>
</figure>
<p align="center">
Figure 1. Start the backup procedure. (The wallet owner)
</p>
  
  As a trusted friend of the wallet owner, the user can click the shared link to start to help the wallet owners backup their wallet. First, entering the name and requesting the wallet ower for a pin code to verify.
  
<figure class="third">
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60416556-b44f0c80-9c10-11e9-8a9b-66d055bded5e.png" width="320"/>
<img src="https://user-images.githubusercontent.com/21156334/60416558-b618d000-9c10-11e9-9e4d-f68e8f4ee184.png" width="320"/>
<img src="https://user-images.githubusercontent.com/21156334/60416560-b87b2a00-9c10-11e9-9190-2e5ab9acf4e9.png" width="320"/>
</p>
</figure>
<p align="center">
Figure 2. Start the backup procedure. (The trusted firend)
</p>
  

After the trusted friend pushed the request button, the wallet owner would receive a notification to notify the owner to generate a pin code for the trusted friend and share the code with his/her.  
  
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60416775-35a69f00-9c11-11e9-8fed-c08ff43f89ba.png" width="320"/>
</p>  
<p align="center">
Figure 3. The wallet owner receives a request from his/her trusted friend.
</p>
  
  After the friend of the wallet owner passed the verification, his/her would be the trusted contact of the owner.  
  
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60416895-8ae2b080-9c11-11e9-9139-1826287734ef.png" width="320"/>
</p>
<p align="center">
Figure 4. The wallet owner finished the backup procedure.
</p>

## 3.3 Start the recovery procedure
Developers can easily start the restore procedure by calling:  
``` java
mZionSkrSdkManager.startSkrRestore(this);
```  
Same as the backup procedure, choosing an account that was used to store the trusted contact data. The wallet owners may recover the wallet by finding at least 3 of their trusted contacts and send the restore links to them.  

<p align="center">
<figure class="half">  
<img src="https://user-images.githubusercontent.com/21156334/60418264-16aa0c00-9c15-11e9-9b85-5e975041fc0d.png" width="320" />  
<img src="https://user-images.githubusercontent.com/21156334/60418520-afd92280-9c15-11e9-9faa-dab1b88f9ac0.png" width="320" />
</figure>  
</p>
<p align="center">
Figure 5. Start the recovery procedure. (The wallet owner login)
</p>

Friends of the owner can click the link to generate a pin code then share the code to the owner.  

<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60418706-342ba580-9c16-11e9-9631-6d8996a2e54c.png" width="320" />
</p>
<p align="center">
Figure 6. Start the recovery procedure. (The trusted contact generates a pin code)
</p>

The owner needs to enter the pin code to each field and wait for passing the verification. When all the pin code fields passed the verification, the owner could push the "Next" button to recover the wallet.  

<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60419409-c7b1a600-9c17-11e9-9e25-bd74eb972d1f.png" width="320" />
</p>
<p align="center">
Figure 7. The wallet owner entered the pin code.
</p>

After recovering the wallet, Zion-SKR-SDK will automatically send the new backup to the trusted contacts who help the owner recover the wallet.  

<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60419485-f760ae00-9c17-11e9-924b-908158684383.png" width="320" />
</p>
<p align="center">
Figure 8. Successfully restored the wallet.
</p>

However, the trusted contact who did not participate in the recovery procedure will turn to the bad status (indicated by a red dot). The owner can choose to resend a shared link to him/her or to remove this guy from the trusted contact list.  


## 3.4 Other APIs
The following table shows the usage of other APIs.  

| API | Description |
| ----- | ----- |
| launchSkrRequestsActivity | Launch an activity that shows the pending requests of backup or recovery procedure. |
| getSkrRequestsCount | Get the count of pending requests of backup or recovery procedure. |
| getIsSkrActive | An asynchronous method to check if Social Key Recovery is active (return true if the number of valid backups >= 3). |

<p align="center">  
Table 2. Description of other APIs
</p>

### 3.4.1 Reconnection Remind
After recovering the wallet by SKR, only 3 trusted contacts (who help the wallet owner recover the wallet) can automatically get the new backup from the wallet owner.

- We provide an API for notifying the wallet owner about the trusted contacts who disconnect with the owner after restoring the wallet.

```java
List<String> reconnectNameList = ReconnectNameUtils.getNameList(context);
```

- You can clear the name list by calling:  

```java
ReconnectNameUtils.clearNameList(context);
```



## 3.5 Other Configuration
To fully customize your own app, there are some configurations you can override SKR-SDK's settings. (i.e. text and notification icon ...)

### 3.5.1 The Text

- OneDrive 
```xml
<string name="client_Id">&clientId;</string>
<string name="msalPrefix">msal&clientId;</string>
```

- Firebase AppLink
```xml
<string name="applink_domain">zionsdkdemo.page.link</string>
<string name="applink_android_package_name">com.htc.wallet.skrsdk.demoapp</string>
<string name="applink_ios_bundle_id">com.htc.ZionSDKDemo</string>
<string name="applink_google_play_link">http://market.android.com/details?id=com.htc.wallet.skrsdk.demoapp</string>
<string name="applink_app_store_link">"https://itunes.apple.com/app/id1442810459?mt=8"</string>
<string name="applink_appstore_id">1442810459</string>
```

- SKR Backup Invitation Message
```xml
<string name="backup_invitation_message_first_part">Hi, \n\n I\'ve designated you as my trusted contact for the Demo App\'s Social Key Recovery feature. \n Please follow the instructions below to \n help me back up my recovery data.\n\n</string>
<string name="backup_invitation_message_second_part">1) Tap this link to download and install Demo App:\n</string>
<string name="backup_invitation_message_third_part">2) When you\'re done, remember to \n ask me for the verification code.\n\n</string>
<string name="backup_invitation_message_fourth_part">Thanks!</string>
```

- SKR Restore Invitation Message
```xml
<string name="restore_invitation_message_first_part">Hi, \n\n As my trusted contact, I need your help to recover my Demo App.\nFor recovery, I need you to do the following.\n\n</string>
<string name="restore_invitation_message_second_part">1) Tap this link and generate a verification code.\n</string>
<string name="restore_invitation_message_third_part">2) Send me the code.\n\n</string>
<string name="restore_invitation_message_fourth_part">Thanks!</string>
```

- SKR Backup Choose Drive message 
```xml
<string name="backup_choose_google_drive_sub_title">To find and restore your trusted contact data from %1$s, select your account and allow Demo App to access your files.</string>
```

- SKR Restore Choose Drive message
```xml
<string name="backup_choose_google_drive_sub_title_for_restore">To recover your Demo App with Social Key Recovery, select your account from %1$s where you previously saved your trusted contact list.</string>
```

- SKR Introduction page
```xml
<string name="backup_introduction_title">What is Social Key Recovery\?</string>
<string name="backup_introduction_sub_title">Social Key Recovery can help you conveniently recover your Demo App from your trusted friends or family.</string>
<string name="backup_introduction_first_warning_title">1.</string>
<string name="backup_introduction_first_warning">Invite 3 to 5 people to be trusted contacts who can help recover your Demo App.</string>
<string name="backup_introduction_second_warning_title">2.</string>
<string name="backup_introduction_second_warning">Your trusted contacts can send a code to help you recover your Demo App.</string>
```

### 3.5.2 Notification Icon
Developers can add a customized icon to the resource directory with filename "stat_notify_skr". The default notification icon will be overridden.

```java
./src/main/res/drawable-xxxhdpi/stat_notify_skr.png 
```