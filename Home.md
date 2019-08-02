# Zion-SKR-SDK
Integration guide for using Zion Vault's Social Key Recovery feature in your wallet app.  

# 1. Introduction
Zion-SKR-SDK (Zion Social Key Recovery SDK) is an Android SDK that provides a way to back up and recover your wallet from user's social connections. We use Shamir's Secret Sharing to split the partial seeds. As a seed operation, this feature is performed in the TrustZone and can be used via [ZKMA](https://github.com/htczion/ZKMA). Users opting in to SKR can invite up to 5 of their contacts to be trusted contacts who help back up their wallet. The user's trusted contact list will be stored on their Google Drive or Microsoft OneDrive. When the user needs to restore their wallet, any 3 of their trusted contacts can help recover it.  

# 2. Environment Setup
Zion-SKR-SDK is packaged as an AAR file that can be easily imported into your Android app project.  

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
There are several ways to launch backup and recovery, which will be introduced in this section. Additional related APIs are also provided.
## 3.1 Initializing the SDK via ZionSkrSdkManager
### 3.1.1 ZionSkrSdkManager
ZionSkrSdkManger allows developer wallet apps interact with  Zion-SKR-SDK.
### 3.1.2 Implementing adapters
Zion-SKR-SDK defines several adapters to bridge the data from apps to the SDK. Developers need to implement these adapters to use Zion-SKR-SDK.  

| Adapter | Description | Methods | Condition |
| ----- | ----- | ----- | :-----: |
| WalletAdapter | To help Zion-SKR-SDK get the unique id registered by using [ZKMA](https://github.com/htczion/ZKMA/wiki#35-register-your-wallet).  | getUniqueId  | Mandatory  |
| ApiKeyAdapter  | To allow Zion-SKR-SDK to get the API keys.  | getGoogleApiKey<br>getGoogleClientId<br>getGoogleClientSecret<br>getTZApiKeyStage<br>getTZApiKeyProduction<br>getAesKey<br>getSafetyNetApiKeyStage<br>getSafetyNetApiKeyProduction  | Mandatory |
| EntryActivityAdapter  | Developers can assign their expected entry activity to Zion-SKR-SDK. | getEntryActivityClass  | optional  |  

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

  
### 3.1.3 Initializing the SDK using ZionSkrSdkManager.Params
After implementing the adapters, create a ZionSkrSdkManager.Params, then initialize the SDK.  
```java
ZionSkrSdkManager.Params params =   
        new ZionSkrSdkManager.Params(context)  
                .setWalletAdapter(walletAdapter)  
                .setApiKeyAdapter(apiKeyAdapter);  
  
// Init ZionSkrSdkManager  
ZionSkrSdkManager.init(params);
```  

Note: SDK initialization implementation is recomended in Application.java of developer apps.  

## 3.2 Start the backup procedure
Developers can easily start the backup procedure by acquiring a ZionSkrSdkManager instance:  
```java
ZionSkrSdkManager mZionSkrSdkManager = ZionSkrSdkManager.getInstance();  
```  
then calling:  
```java
mZionSkrSdkManager.startSkrBackup(this);
```  
The social key recovery introduction page will appear when starting the backup procedure for the first time (Figure 1). Wallet owners can push the setup button to be taken to the next page, where they will be prompted choose an account for storing the backup data. After that, they can share invitation links with their trusted contacts to help back up their wallet.  
  
<figure class="third">
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60415989-5110aa80-9c0f-11e9-9ba5-a8992e7b35a1.png" width="320"/>  
<img src="https://user-images.githubusercontent.com/21156334/60416101-90d79200-9c0f-11e9-822b-096971a9b2d7.png" width="320"/>  
<img src="https://user-images.githubusercontent.com/21156334/60416148-abaa0680-9c0f-11e9-8cae-ae3efd8cf856.png" width="320"/>  
</p>
</figure>
<p align="center">
Figure 1. Starting the backup procedure (wallet owner)
</p>
  
  As a trusted contact of the wallet owner, the user can click the shared link to start the backup process for the owner. First, the trusted contact must enter their name and request a PIN from the wallet owner for verification.
  
<figure class="third">
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60416556-b44f0c80-9c10-11e9-8a9b-66d055bded5e.png" width="320"/>
<img src="https://user-images.githubusercontent.com/21156334/60416558-b618d000-9c10-11e9-9e4d-f68e8f4ee184.png" width="320"/>
<img src="https://user-images.githubusercontent.com/21156334/60416560-b87b2a00-9c10-11e9-9190-2e5ab9acf4e9.png" width="320"/>
</p>
</figure>
<p align="center">
Figure 2. Starting the backup procedure (The trusted friend)
</p>
  

After the trusted contact taps the request button, the wallet owner will receive a notification to generate a PIN for the trusted contact and share it with them.  
  
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60416775-35a69f00-9c11-11e9-8fed-c08ff43f89ba.png" width="320"/>
</p>  
<p align="center">
Figure 3. The wallet owner receives a request from their trusted contact
</p>
  
  After a trusted contact completes verification, they will be able to help the wallet owner recover their wallet.  
  
<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60416895-8ae2b080-9c11-11e9-9139-1826287734ef.png" width="320"/>
</p>
<p align="center">
Figure 4. The wallet owner finishing the backup procedure
</p>

## 3.3 Start the recovery procedure
Developers can easily start the restore procedure by calling:  
``` java
mZionSkrSdkManager.startSkrRestore(this);
```  
Like the backup procedure, the user is prompted to choose an account that was used to store their trusted contact list. Wallet owners may recover the wallet by finding at least 3 of their trusted contacts and sending the restore links to them.  

<p align="center">
<figure class="half">  
<img src="https://user-images.githubusercontent.com/21156334/60418264-16aa0c00-9c15-11e9-9b85-5e975041fc0d.png" width="320" />  
<img src="https://user-images.githubusercontent.com/21156334/60418520-afd92280-9c15-11e9-9faa-dab1b88f9ac0.png" width="320" />
</figure>  
</p>
<p align="center">
Figure 5. Starting the recovery procedure (Wallet owner)
</p>

Trusted contacts of the owner can click a link to generate a PIN, then share it with the wallet owner.  

<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60418706-342ba580-9c16-11e9-9631-6d8996a2e54c.png" width="320" />
</p>
<p align="center">
Figure 6. Starting the recovery procedure (Trusted contact generates PIN)
</p>

The owner needs to enter a PIN in each field and waits verification. When all PIN fields have been verified, the owner can tap "Next" to recover their wallet.  

<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60419409-c7b1a600-9c17-11e9-9e25-bd74eb972d1f.png" width="320" />
</p>
<p align="center">
Figure 7. Wallet owner enters PINs
</p>

After wallet recovery, Zion-SKR-SDK will automatically send new backup data to the trusted contacts who helped the owner recover their wallet.  

<p align="center">
<img src="https://user-images.githubusercontent.com/21156334/60419485-f760ae00-9c17-11e9-924b-908158684383.png" width="320" />
</p>
<p align="center">
Figure 8. Wallet restored successfully
</p>

However, trusted contacts who did not participate in the recovery procedure will be set to "Problem detected" status (indicated by a red dot). The owner can choose to resend a shared link to them, or to remove them from the trusted contact list.  


## 3.4 Other APIs
The following table describes other APIs.  

| API | Description |
| ----- | ----- |
| launchSkrRequestsActivity | Launch an activity showing pending requests of backup or recovery procedure. |
| getSkrRequestsCount | Get the count of pending backup or recovery requests. |
| getIsSkrActive | An asynchronous method to check if Social Key Recovery is active (returns true if the number of valid backups >= 3). |

<p align="center">  
Table 2. Description of other APIs
</p>

### 3.4.1 Reconnection Reminder
After recovering a wallet with SKR, only the 3 trusted contacts who helped the owner recover automatically get new backup data.

- We provide an API for notifying the wallet owner about trusted contacts who disconnect from the owner after restoring the wallet.

```java
List<String> reconnectNameList = ReconnectNameUtils.getNameList(context);
```

- You can clear the name list by calling:  

```java
ReconnectNameUtils.clearNameList(context);
```



## 3.5 Other Configuration
There are options that can be overridden in SKR-SDK settings to allow more app customization, such as text, notification icons, etc.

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
