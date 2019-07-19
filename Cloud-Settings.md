# Introduction

Zion SKR SDK uses several cloud services, including Firebase from Google and OneDrive from Microsoft to help user exchange their public keys, encrypted partial seeds and store their trusted contacts. Below is a simple architecture descibe how those cloud functions work.

<img src="https://user-images.githubusercontent.com/7049570/61018969-1f47d280-a3cb-11e9-8006-1867fcb6b4f1.jpg">

# 1. Add Firebase project for your apps

## 1.1 Create a new Firebase project in firebase console

Go to [firebase console](https://console.firebase.google.com/), click **Create a project** and fill in your project name to generate a new firebase project.

Note: When you create a new project in Firebase, it will generate a project in Google Cloud Platform (GCP) automatically.

<img src="https://user-images.githubusercontent.com/7049570/60174921-c01f8500-9844-11e9-9714-a5228711a7f5.png" width="800">

## 1.2 Register your apps with Firebase

Click setting icon on the right side of **Project Overview** and choose **Project settings**

<img src="https://user-images.githubusercontent.com/7049570/60231965-b2621200-98cd-11e9-9202-dbd0db079bc9.jpg" width="800">

Click Android icon in **Your apps** section and fill in **Android package name**.

| Field  | Description |
| :------| :------------------- |
|Android package name   | Your app's [application ID](https://developer.android.com/studio/build/application-id)| 

<img src="https://user-images.githubusercontent.com/7049570/60175018-f78e3180-9844-11e9-8836-2c8c488d76d5.png" width="400">

## 1.3 Add SHA certificate fingerprintes in your Android apps

| Type   | Description          |
| :------| :------------------- |
|SHA-1   | Used to create an OAuth2 client and API key for your app.| 
|SHA-256 | Used for configuring Firebase dynamic links.| 

Use [keytool](https://developers.google.com/android/guides/client-auth) to generate SHA-1 and SHA-256 fingerprints: 

```
keytool -exportcert -list -v \-alias <your-key-name> -keystore <path-to-production-keystore> 
```

Example:

```
$ keytool -exportcert -list -v \-alias demo -keystore ./Zion-SKR-SDK/app/private/demo.jks 

Enter keystore password: 

Alias name: demo 

Creation date: 2019/6/3 

Entry type: PrivateKeyEntry 

Certificate chain length: 1 

Certificate[1]: 

Owner: CN=demo 

Issuer: CN=demo 

Serial number: 783899dd 

Valid from: Mon Jun 03 17:20:06 CST 2019 until: Fri May 27 17:20:06 CST 2044 

Certificate fingerprints: 

     MD5:  D8:7F:2A:45:52:0B:E7:13:63:3B:55:C8:C4:D0:95:B3 

     SHA1: 7A:F4:E6:26:66:82:25:75:43:20:41:EF:EB:DF:EC:3D:87:1A:CD:99 

     SHA256: C6:98:21:05:5C:DB:31:6A:28:B0:35:0E:26:5D:7F:B6:B1:D7:5E:54:81:06:29:54:6A:70:52:8B:05:5E:FE:B9 

Signature algorithm name: SHA256withRSA 

Subject public key algorithm: 2048-bit RSA key

version: 3 
```

Click **Add fingerprint** to add SHA-1 and SHA-256 certificate fingerprints.

<img src="https://user-images.githubusercontent.com/7049570/60175141-48058f00-9845-11e9-85aa-c861f46cb10b.png" width="800">

Note: SHA-1 and SHA-256 certificate fingerprints will add in your GCP project automatically when you add them in firebase project.

## 1.4 Add Firebase configurations in your Android porject

Download **google-services.json** and add the file into the module (app-level) directory of your app (project_name/app/).

Example: 

<img src="https://user-images.githubusercontent.com/7049570/60175172-581d6e80-9845-11e9-9ede-d31409f21f6d.png">

## 1.4.1 Add the google-services plugin and dependencies in gradle file

To enable firebase products, add the google-services plugin to your Gradle files. 

(1) Include the Google Services plugin in project-level gradle (build.gradle) file

Example:

```Java
buildscript { 
 
  repositories { 
    google() // Google's Maven repository 
    ... 
   } 
  dependencies { 
    ... 
    classpath 'com.google.gms:google-services:4.2.0'  // google- services plugin 
  } 
} 
 
  allprojects { 
     repositories { 
     google() // Google's Maven repository 
     ... 
  } 
} 
```

(2) Include the Googel Play Services plugin in your module (app-level) Gradle file (app/build.gradle)

Example:

```Java
apply plugin: 'com.android.application' 
apply plugin: 'com.google.gms.google-services' // Google Play services Gradle plugin 

android { 
 ... 
} 
... 
```
---

# 2. Firebase Cloud Messaging (FCM)

[Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) is a cross-platform messaging solution that lets you reliably deliver messages at no cost.

The server side of Firebase Cloud Messaging consists of [two components](https://firebase.google.com/docs/cloud-messaging/server): the FCM backend server and your app server or other trusted server environment. 

## 2.1 How Zion-SKR-SDK send message

In Zion-SKR-SDK, we use FCM backend server and Firebase Cloud Function as FCM server side. Below is a simple example describe how Zion-SKR-SDK send message:

<img src="https://user-images.githubusercontent.com/7049570/60228844-98710100-98c6-11e9-99c7-85cac1cb3cd0.jpg">

Sender (Amy) → Firebase Cloud Function → FCM server → Receiver (Bob) 

(1) Function triggers on writes to the Realtime Database when Amy’s device send message.

(2) Function compose the message to send via FCM.

(3) FCM send message to Bob's device.

## 2.2 Set up iOS app configuration

The Firebase Cloud Messaging APNs interface uses the Apple Push Notification service (APNs) to send messages to iOS app, and Android does not require specific setting.

(1) In Firebase console, click **Project setting** and select **CLOUD MESSAGING** tab.

(2) Upload your APNs authentication key to Firebase. If you don't already have an APNs authentication key, see [Configuring APNs with FCM](https://firebase.google.com/docs/cloud-messaging/ios/certs).

<img src="https://user-images.githubusercontent.com/7049570/60257138-75b20d00-9905-11e9-99e5-f8ce6f6542db.jpg">

## 2.3 How to test

In firebase console, click **Cloud Messaging** section on the left.

You can send notification messages to iOS and Android devices using the notifications composer in the Firebase console.

<img src="https://user-images.githubusercontent.com/7049570/60324038-43141d00-99b6-11e9-8e9b-6d0d6e7d2c54.png">

Test on device

(1) Click **New Notification**

<img src="https://user-images.githubusercontent.com/7049570/60324367-2fb58180-99b7-11e9-9c92-4901eaaa1a92.png">

(2) Fill in **Notification title** and **Notification text** fields

Example:

<img src="https://user-images.githubusercontent.com/7049570/60324570-b8ccb880-99b7-11e9-9d08-3912873f7e33.png">

(3) Click **Send text message** and add a FCM registration token

Example:

<img src="https://user-images.githubusercontent.com/7049570/60324045-46a7a400-99b6-11e9-8a7c-e4aa825f7688.png" width="400">

(4) Click **test** and the specific device will receive the test notification.

Example: 

<img src="https://user-images.githubusercontent.com/7049570/60324058-49a29480-99b6-11e9-9bc9-cd57268ed73c.png" width="250">


Test on target apps

(1) Click **New Notification**

(2) Fill in **Notification title** and **Notification text** fields

(3) Select target user

Example:

<img src="https://user-images.githubusercontent.com/7049570/60324046-46a7a400-99b6-11e9-8c43-5d297d1509ba.png">

(4) Click **review** and target apps will receive the test notification

Example: 

<img src="https://user-images.githubusercontent.com/7049570/60324058-49a29480-99b6-11e9-9bc9-cd57268ed73c.png" width="250">

---

# 3. Firebase Cloud Function

[Cloud Functions for Firebase](https://firebase.google.com/docs/functions) let you automatically run backend code in response to events triggered by Firebase features and HTTPS requests.

## 3.1 Zion-SKR-SDK firebase function

In Zion-SKR-SDK, function is triggered when get Realtime Datbase path: **/message/{pushId}** onWrite() event. First, it get the constants which are written to database, then uses receiver token to get device platform to compose and send different payload via FCM. After FCM send message successfully, delete the data which are written in database. Below is the flow of how Zion-SKR-SDK firebase function composes the message.

<img src="https://user-images.githubusercontent.com/7049570/60956825-25d83a80-a336-11e9-8553-e837dae9f8db.jpg">

## 3.2 Message

## 3.2.1 Message Type

There are [two types of message](https://firebase.google.com/docs/cloud-messaging/concept-options#notifications_and_data_messages) you can send to clients in FCM.

| Type                    | Description                     |
| :-----------------------| :------------------- |
|Notification messages    | Handled by the FCM SDK automatically.| 
|Data messages            | Handled by the client app.| 

In Zion-SKR-SDK, it also needs to send notification message on iOS device, because it can’t receive data message if app has been killed, so it need to show notification message to notify user.

Note: MessageType *TYPE_CHECK_BACKUP_STATUS*, which is used to check the backup data status, it only needs to show badge on iOS device. MessageType *TYPE_REPORT_BACKUP_EXISTED*, which is used to notify friend to keep the backup, it would not show notification on iOS device.

## 3.2.2 Payload

(1) Payload on Android device 

```javascript
payload = { 
    data: { 
        message: MESSAGE,
        messageType: MESSAGE_TYPE, 
        sender: SENDER, 
        receiver: RECEIVER 
    } 
}; 
```

(2) Payload on iOS device

- MessageType is *TYPE_CHECK_BACKUP_STATUS*

```javascript
payload = { 
    notification:{ 
        title: "", 
        body: "", 
        badge: 1 
    }, 
    data: { 
        message: MESSAGE, 
        messageType: MESSAGE_TYPE, 
        sender: SENDER, 
        receiver: RECEIVER 
    } 
}; 
```

- MessageType is *TYPE_REPORT_BACKUP_EXISTED*

```javascript
payload = { 
    data: { 
        message: MESSAGE,
        messageType: MESSAGE_TYPE, 
        sender: SENDER, 
        receiver: RECEIVER 
    } 
}; 
```

- Other MessageType

```javascript
payload = { 
    notification: { 
        title: TITLE, 
        body: BODY 
    }, 
    data: { 
        message: MESSAGE, 
        messageType: MESSAGE_TYPE, 
        sender: SENDER, 
        receiver: RECEIVER 
    } 
}; 
```

## 3.4 [Set up Node.js and the Firebase CLI](https://firebase.google.com/docs/functions/get-started#set-up-node.js-and-the-firebase-cli)

Install the Firebase CLI via npm: 

```bash
npm install -g firebase-tools 
```
Example:

<img src="https://user-images.githubusercontent.com/7049570/60231403-ac6b3180-98cb-11e9-9ce2-c1cc15c34519.jpg" width="800">

## 3.5 [Initialize Firebase SDK for Cloud Functions](https://firebase.google.com/docs/functions/get-started#initialize-firebase-sdk-for-cloud-functions)

(1) Run **firebase login** to log in via the browser and authenticate the firebase tool

```bash
firebase login 
```

Example:

<img src="https://user-images.githubusercontent.com/7049570/60231414-b2611280-98cb-11e9-807e-03296448ae46.jpg" width="800">

(2) Go to your Firebase project directory and Run **firebase init functions**

```bash
firebase init functions 
```

Example:

<img src="https://user-images.githubusercontent.com/7049570/60231415-b2611280-98cb-11e9-9e86-270396f9c9ff.jpg" width="800">

(3) Firebase function project structure 

After run init functions complete successfully, your project structure looks like this:

https://firebase.google.com/docs/functions/get-started#initialize-firebase-sdk-for-cloud-functions

```bash
myproject
 +- .firebaserc    # Hidden file that helps you quickly switch between
 |                 # projects with `firebase use`
 |
 +- firebase.json  # Describes properties for your project
 |
 +- functions/     # Directory containing all your functions code
      |
      +- .eslintrc.json  # Optional file containing rules for JavaScript linting.
      |
      +- package.json  # npm package file describing your Cloud Functions code
      |
      +- index.js      # main source file for your Cloud Functions code
      |
      +- node_modules/ # directory where your dependencies (declared in
                       # package.json) are installed
```

## 3.6 Modify source in your Cloud Functions project

(1) Get Cloud Messaging Server key: 

In Firebase console, click **Project setting** and select **Cloud Messaging** tab. Get the token value of **Server key** in **Project credentials** section.

| Name         | Description          |
| :------------| :------------------- |
|Server key    |To authorize a persistent connection to FCM.| 

<img src="https://user-images.githubusercontent.com/7049570/60231416-b2611280-98cb-11e9-9f5a-6a8b7691f084.jpg">

(2) Modify **index.js** file 

index.js file is in package_name/functions/index.js, copy to your function project and modify constant **SERVER_KEY** and **TITLE** value.

| Name         | Description          |
| :------------| :------------------- |
| SERVER_KEY    | Obtain from Cloud Messaging Server key.| 
| TITLE         | Your app's name. It is notification title, shows on iOS device.|

```javascript
... 
exports.pushMessage = functions.database.ref('/message/{pushId}').onWrite((change, context) => { 
const afterData = change.after.val(); 
... 

const KEY = afterData.key 
const MESSAGE = afterData.message 
const SENDER = afterData.sender 
const RECEIVER = afterData.receiver 
const MESSAGE_TYPE = afterData.messageType.toString() 
const TYPE_CHECK_BACKUP_STATUS = "13" 
const BADGE = "1" 
const TITLE = "APP Name" // Line 24: Change to your app’s name 
const SERVER_KEY = "Please fill in your FCM Server key" // Line 25: Change to your server key 
...
```

## 3.7 Deploy functions

```
firebase deploy --only functions 
```

Example:

<img src="https://user-images.githubusercontent.com/7049570/60231543-2f8c8780-98cc-11e9-92d0-e08e30aeeb06.jpg" width="800">

After function deploy complete, you can see it in the **Firebase Functions dashboard** and **GCP Cloud Functions**. 

In Firebase console click **Functions** section on the left.
<img src="https://user-images.githubusercontent.com/7049570/60231418-b2f9a900-98cb-11e9-8e5b-18a3761848b8.png" >

In GCP, click **Navigation menu** on the left and choose **Cloud Functions**.
<img src="https://user-images.githubusercontent.com/7049570/61447189-0cad3a80-a983-11e9-988e-24e6876d2b86.png" >

## 3.8  How to test

The Cloud Functions shell provides an [interactive shell](https://firebase.google.com/docs/functions/local-shell) for invoking functions with test data. The shell supports all trigger types. 

First, [set up admin credentials for emulated functions](https://firebase.google.com/docs/functions/local-shell#set_up_admin_credentials_optional).

(1) Open the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) pane of the Google Cloud Console.

(2) Make sure that **firebase adminsdk** is selected, and use the options menu at right to select **Create key**. 
<img src="https://user-images.githubusercontent.com/7049570/60231421-b2f9a900-98cb-11e9-884b-a43527db6a74.jpg" >

(3) Select **JSON** for the key type, and click **Create**. 

<img src="https://user-images.githubusercontent.com/7049570/60231422-b3923f80-98cb-11e9-8632-7420e5f5d349.png" width="500">

(4) Set your Google default credentials to point to the downloaded key.

```bash
$ export GOOGLE_APPLICATION_CREDENTIALS="path/to/key.json" 
```

Then, use Cloud Functions shell to invoke function.

(1) Run the following shell with command.
```bash
firebase functions:shell 
```

Example:

<img src="https://user-images.githubusercontent.com/7049570/60231423-b3923f80-98cb-11e9-8973-84a855b70b43.jpg" width="800">

(2) Invoke Realtime database onWrite() function.

Copy the following code to invoke function:

```javascript
pushMessage({before: {}, after: {"key":"TEST","message":"This is for function test","messageType":4,"receiver":"Please fill-in valid token","sender":"Please fill-in valid token"} }) 
```

Example:

```javascript
pushMessage({before: {}, after: {"key":"TEST","message":"This is for function test","messageType":4,"receiver":"eFyq-ByluZ4:APA91bGSYowntDV2rEZpHELIXjJlfukkp1WRBjWcOFAdcJOMia_cTHagrK4cVXNsvKo5UY6QFT2bUO9tXb_zlJBGa4PjIxjJjMMu32sqv2TweLGOvJViQGhA9da1W9JdrEPZVqyGhRP2","sender":"c1ERH5-ew3s:APA91bFq3mkGE4xmtBHjQUoW6Ik_waI99Yi_id9UVw_DjmZ-priK-vqFpeVxYI6PoYoqrOBASLiGIUzWVC0Ww0VUmKm5LVe-oTlDBHOvVlMRHqRJOzm5b8ezqcSaUeZgUR1PZ63sGybs"} })
```

(3) Get the function test result.

Test Successfully example:

```
> [Debug Message] This is for function test 
> [Debug] Receive platform= ANDROID 
> [Debug Payload] {"data": {"message":"This is for function test","messageType":"4","sender":"e13gSWTA07U:APA91bETV8E4GvCU2qzuSmLwrJCRf7UNXjWtFqogtFii1GJl77H37EdhuIoN-0UTGxvZRXsljqyuBv8hft2E8WHBA8OB1sjt2FLqpl2EIGP0sETFslIIk3QoRhZUYvA-wkm-25IXX2Hh","receiver":"cgOIwGpnq0c:APA91bG7KTiBvzUSrlAmydpQJXQKCE7soHFy8pxTJ4EL1ZQj0VZ5jMLon7-X-mBFbPG01xqPT50dTRZJiYhLusg5FRz7R7Fi9QdfhvI4rhWFKEx00q2BrExxHHJ_K6lLh1PApE9d3Zg8"}} 
> [Debug Options] {"content_available":true} 
> Successfully sent message: [object Object] 
```

Note: If you don’t set up the **admin credentials**, you will get following error message: 

```
Error sending message: Error: Credential implementation provided to initializeApp() via the "credential" property failed to fetch a valid Google OAuth2 access token with the following error:
 "Error fetching access token: invalid_grant (Bad Request)". There are two likely causes: (1) your server time is not properly synced or (2) your certificate key file has been revoked. To solve (1), re-sync the time on your server. To solve (2), make sure the key ID for your key file is still present at https://console.firebase.google.com/iam-admin/serviceaccounts/project. If not, generate a new key file at https://console.firebase.google.com/project/_/settings/serviceaccounts/adminsdk. 
```
---

# 4. Firebase Realtime Database

[Firebase Realtime Database](https://firebase.google.com/docs/database) is a cloud-hosted database. Data is stored as JSON and synchronized in realtime to every connected client. 

In Zion-SKR-SDK, Realtime Database is used to trigger function when wirte data to it. 

## 4.1 Create Realtime Database

In firebase console, click **Database** section on the left. Find Realtime Database and click **Create databse**

<img src="https://user-images.githubusercontent.com/7049570/60232819-5056dc00-98d0-11e9-8d5c-5fe9b2d0724c.png">

Choose **Start in locked mode** and click **Enable** to create a realtime databse.

<img src="https://user-images.githubusercontent.com/7049570/60232820-5056dc00-98d0-11e9-978e-39acf3a8a732.png" width="800" >

## 4.2 Add rules

Firebase Realtime Database [Rules](https://firebase.google.com/docs/database/security) determine who has read and write access to your database, how your data is 
structured, and what indexes exist. 

Realtime Database Rules have a JavaScript-like syntax and come in four rule types, and following are the types we have used.

| Rule Types   | Description          |
| :------------| :------------------- |
| .read    | Describes if and when data is allowed to be read by users.| 
| .write   | Describes if and when data is allowed to be written.|
| .validate| Defines what a correctly formatted value will look like.|

Select the **Rules** tab and change the rules for your database.

<img src="https://user-images.githubusercontent.com/7049570/60233190-e63f3680-98d1-11e9-8f85-9719e81df8c3.png">

It use *.validate* rule to prevent client write wrong or empty data to realtime database, copy following rules to your realtime database.

```javascript
{
  "rules": {
    ".read": true,
    ".write": true,
       "message":{
        "$db_key":{
      ".validate": "
          $db_key == newData.child('key').val() &&
          newData.child('sender').val().length > 0 &&
          newData.child('receiver').val().length > 0 &&
          newData.child('message').val().length > 0" 
        }               
       },"$name":{
          ".validate": "$name == 'message'"
        }
  }
}
```

## 4.3 Zion-SKR-SDK data model in Realtime Database

All Firebase Realtime Database data is stored as JSON objects.

Zion-SKR-SDK data model:

```json
{
  "message" : {
    "-LiCZlqZjHP9fnUtDV3v" : {
      "key" : "-LiCZlqZjHP9fnUtDV3v",
      "message" : "{\"key_phone_model\":\"HTC_2Q4D100\",\"key_name\":\"Test\",......}",
      "messageType" : 1,
      "receiver" : "dxPq7CkC7CU:......",
      "sender" : "f0iwI9liPgs:........"
    }
  }
}
```

## 4.4 How to test

Before publish the change of Realtime Database rules, you can use simulator to test.

Click **simulator**.

<img src="https://user-images.githubusercontent.com/7049570/60232822-5056dc00-98d0-11e9-9d7b-c9cb54edcc79.jpg">

Example:

(1) Select **set** in **Simulation type**.

(2) Fill in **message** in **Location** field.

(3) Copy the following data in Data (JSON).

Example data 1:

```json
{
    "-LiC9h-PhfCp_fWC024U": {
        "key":"-LiC9h-PhfCp_fWC024U",
        "sender":"aaa_token",
        "receiver":"bbb_token",
        "message": "hihihi"
    } 
}
```

Example data 2:

```json
{
    "-LiC9h-PhfCp_fWC024U": {
        "key":"-LiC9h-PhfCp_fWC024U",
        "sender":"aaa_token",
        "receiver":"bbb_token",
        "message": ""
    }
}
```

(4) click **run** to get simulation results.

It shows **Simulated set allowed** if write successful, otherwise it shows **Simulated set denied**. You can click **Details** to get more information. 

Write successful exmple: 

<img src="https://user-images.githubusercontent.com/7049570/60233192-e63f3680-98d1-11e9-8f7f-d49e2e3f5423.png" width="800" >

Write failed exmple:

<img src="https://user-images.githubusercontent.com/7049570/60233193-e63f3680-98d1-11e9-895e-1b1c13c12a65.png" width="800" >

---

# 5. Firebase Dynamic link

[Firebase dynamic links](https://firebase.google.com/docs/dynamic-links) are links that they can be taken directly to the linked content in your native app. If your app isn't yet installed, the user is sent to the Play Store or App Store to install your app (unless you specify otherwise), and your app opens.

In Zion-SKR-SDK, we use dynamic link to set up initial connect with firends. When user uses SKR to backup/restore wallet, it will create a firebase dynamic link and share it to friends via email or other social media apps if user clicks **Share invitation** button. When friends click the dynamic link, it will open the specify activity in Zion App, if Zion isn't installed, it will open Play Store or App Store page. Below is an example describe how Zion-SDK-SKR dynamic link work:

<img src="https://user-images.githubusercontent.com/7049570/60958188-85374a00-a338-11e9-8ca5-1545f182712f.jpg">

## 5.1 Set a domian for your Dynamic links

In the Firebase console, click  **Dynamic Links** section on the left. Then, click **Get started** and fill in a domain name you want to use for your dynamic links. 

<img src="https://user-images.githubusercontent.com/7049570/60233798-79796b80-98d4-11e9-85dc-4c37891c1316.png" width="800" >

Note: You can use a domain you own or a free Google-provided domain.

Example:

```
zionsdkdemo.page.link
```

## 5.2 Set up the parameters in your app

You need to set up following parameters in **res/values/string.xml**.

| Parameter name               | Description          |
| :----------------------------| :------------------- |
|applink_domain                | Your dynamic link domain name | 
|applink_android_package_name  | Your Android app's package name| 
|applink_ios_bundle_id         | Your iOS app's bundle id| 
|applink_google_play_link      | Play Store link to open when the app isn't installed| 
|applink_app_store_link        | App Store link to open when the app isn't installed| 
|applink_appstore_id           | Your iOS app's App Store ID| 

Example:

```xml
<string name="applink_domain">zionsdkdemo.page.link</string> 

<string name="applink_android_package_name">com.htc.wallet.skrsdk.demoapp</string> 

<string name="applink_ios_bundle_id">com.htc.ZionSDKDemo</string> 

<string name="applink_google_play_link">http://market.android.com/details?id=com.htc.wallet.skrsdk.demoapp</string> 

<string name="applink_app_store_link">"https://itunes.apple.com/app/id1442810459?mt=8"</string> 

<string name="applink_appstore_id">1442810459</string> 
```
## 5.3 Generate dynamic links

After set up domain name in firebase console and parameters in strings.xml completely, you can generate your dynamic link when use Zion-SKR-SDK.

Example:

```
https://zionsdkdemo.page.link/jnfofrTn26BQJD1v7
```

## 5.4 How to test

You can debug your link by adding the **d=1** parameter to your dynamic link.

Example:

```
https://zionsdkdemo.page.link/jnfofrTn26BQJD1v7?d=1
```

And you can preview your Dynamic Links' behavior on different platforms and configurations with an automatically-generated flowchart.

Example:

<img src="https://user-images.githubusercontent.com/7049570/60961991-e0b90600-a33f-11e9-8a20-b3fb7812a4a1.png">

---

# 6. Google OAuth 2.0

Google APIs use the [OAuth 2.0](https://developers.google.com/identity/protocols/OAuth2) protocol for authentication and authorization. In Zion-SKR-SDK, it uses Google Drive or OneDrive to backup trusted contacts file, so it needs to use OAuth 2.0 to access Google Drive API.

Require providing the **SHA-1** of your signing certificate to create an OAuth2 client and API key for your app. Check if you have added **SHA-1 certificate fingerprints** in firebase project (it will create in GCP project automatically when you add it in firebase project). 

## 6.1 Set up Support email and Public-facing name in firebase project
In firebase console, click **Project settings** and select **General** tab. And setting the value in **Public settings** section.

| Name               | Description                     |
| :----------------------------| :------------------- |
|Public-facing name| The name presented to users when they are shown any public instances of your project.| 
|Support email | The email address presented to users when they are authenticating with Google.| 

<img src="https://user-images.githubusercontent.com/7049570/60245522-5a3c0780-98ef-11e9-886c-2cd932f2c7f3.jpg">

Public-facing name shows on Zion-SKR-SDK demo app:

<img src="https://user-images.githubusercontent.com/7049570/61505487-90ae0380-aa11-11e9-8346-29b3e2616f21.png" width="300">

Support email shows on Zion-SKR-SDK demo app:

<img src="https://user-images.githubusercontent.com/7049570/61505463-82f87e00-aa11-11e9-85c3-a38e073b5648.png" width="300">

## 6.2 Get parameters in GCP and Firebase console

In Zion-SKR-SDK, you need to provide GoogleApiKey, GoogleClientId and GoogleClientSecret value, which are used for Google OAuth 2.0.

(1) GoogleApiKey: Obtained the value  from [Firebase Console](https://console.firebase.google.com/). 

 Click **Project settings** and select **General** tab, the **Web API Key** value is GoogleApiKey.
 
 <img src="https://user-images.githubusercontent.com/7049570/60245525-5ad49e00-98ef-11e9-9191-b840d40771a1.jpg">

(2) GoogleClientId: The client ID for your application. Obtained the value from [API Console](https://console.developers.google.com/). 

In GCP, click **Navigation menu** on the left and choose **API & Services > Credentials**.

In **OAuth 2.0 client IDs** section, find **Web client (auto created by Google Service)**, the value of **Client ID** is GoogleClientId.

 <img src="https://user-images.githubusercontent.com/7049570/60245526-5ad49e00-98ef-11e9-95c8-be577ba5cfc8.jpg">

(3) GoogleClientSecret: Obtained the value  from [API Console](https://console.developers.google.com/).

In GCP, click **Navigation menu** on the left and choose **API & Services > Credentials**.

In **OAuth 2.0 client IDs** section, find **Web client (auto created by Google Service)** and click on it, then you can get the value of **Client secret**, which is GoogleClientSecret.

 <img src="https://user-images.githubusercontent.com/7049570/60245527-5ad49e00-98ef-11e9-94de-d10b59211665.jpg">

## 6.3 Set up parameters in your app

In Zion-SKR-SDK, you have to set up getGoogleApiKey(), getGoogleClientId() and getGoogleClientSecret() return value.

Example:

```java
// ApiKeyAdapter
ApiKeyAdapter apiKeyAdapter = new ApiKeyAdapter() {
            @Override
            public String getGoogleApiKey() {
                return "GOOGLE API KEY";
            }

            @Override
            public String getGoogleClientId() {
                return "GOOGLE CLIENT ID";
            }

            @Override
            public String getGoogleClientSecret() {
                return "GOOGLE CLIENT SECRET";
            }
            ...
        };

        ZionSkrSdkManager.Builder builder = new ZionSkrSdkManager.Builder(context)
                .setWalletAdapter(walletAdapter)
                ...;

        // Init ZionSkrSdkManager
        ZionSkrSdkManager.init(builder);
```
---

# 7. Microsoft OneDrive

OneDrive API use OAuth 2.0 for authorization. In Zion-SKR-SDK, it uses Google Drive or OneDrive to backup trusted contacts file. It needs to read/write file on OneDrive if user choose to use Onedrive account. 

## 7.1 Register your apps with Microsoft

To use the OneDrive from the Microsoft Graph, you need to first [register your app](https://docs.microsoft.com/en-us/onedrive/developer/rest-api/getting-started/app-registration?view=odsp-graph-online#register-your-app-with-microsoft) and receive an Application ID to represent your application in API calls.

(1) Go to the [Microsoft Application Registration Portal](https://apps.dev.microsoft.com/?referrer=https%3A%2F%2Fdev.onedrive.com). Find **My applications** and click **Add an app**.

 <img src="https://user-images.githubusercontent.com/7049570/60254848-45686f80-9901-11e9-89d8-60f06f6cd2bd.png">

(2) Fill in your app's name and click **Create application**.

 <img src="https://user-images.githubusercontent.com/7049570/60254851-46010600-9901-11e9-97e5-e7ed6485fb0e.png">

(3) Add **Files.ReadWrite.AppFolder** pemission in **Delegated Permissions**, which is in **Microsoft Graph Permissions** section.

**Delegated permissions** are used by apps that have a signed-in user present.

| Permission name               | Description                     |
| :----------------------------| :------------------- |
|Files.ReadWrite.AppFolder| Allows the app to read, create, update and delete files in the application's folder.| 

 <img src="https://user-images.githubusercontent.com/7049570/60254858-46010600-9901-11e9-85c7-bb37f2aaf68a.jpg">

(4) Add **Native Application** in **Platforms**

Click **Add platform** and choose Native Application, it will generate **Custom Redirect URIs** value automatically.

| Name               | Description                     |
| :----------------------------| :------------------- |
|Custom Redirect URIs| Used for redirect when authentication response are sent.| 

 <img src="https://user-images.githubusercontent.com/7049570/60254856-46010600-9901-11e9-8462-a8834c74dd07.jpg">

(5) Click **save** at the bottom of page

After you've completed these steps, an application ID is created for your app and displayed on your new app's properties page.

## 7.2 Set up in your Android apps

(1) Add following code in **AndroidManifest.xml**.

```xml
    <uses-sdk
        tools:overrideLibrary="com.microsoft.identity.msal"/>
```
```xml
    <application>
        <activity
            android:name="com.microsoft.identity.client.BrowserTabActivity"
            android:screenOrientation="portrait">
            <intent-filter>
                <action android:name="android.intent.action.VIEW"/>

                <category android:name="android.intent.category.DEFAULT"/>
                <category android:name="android.intent.category.BROWSABLE"/>

                <data
                    android:host="auth"
                    android:scheme="@string/msalPrefix"/>
            </intent-filter>
        </activity>
        <meta-data
            android:name="https://login.microsoftonline.com/common"
            android:value="authority string"/>
        <meta-data
            android:name="com.microsoft.identity.client.ClientId"
            android:value="@string/client_Id"/>
    </application>
```

(2) Get client ID value for authorization.

You can get your application client id from [Microsoft Application Registration Portal](https://apps.dev.microsoft.com/#/appList).

| Parameter name          | Description                     |
| :-----------------------| :------------------- |
|client_id                | The client ID value created for your application.| 

 <img src="https://user-images.githubusercontent.com/7049570/60254855-46010600-9901-11e9-9ebe-084b430faeaa.jpg">

(3) Add client ID in your app.

Add client_Id and msalPrefix in **string.xml**.

```xml
<!DOCTYPE resources [
    <!ENTITY clientId "APPLICATION _CLIENT_ID">
    ]>

<resources>
    ...
    <!-- OneDrive -->
    <string name="client_Id">&clientId;</string>
    <string name="msalPrefix">msal&clientId;</string>
    ...
</resources>
```
