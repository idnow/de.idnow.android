# Changelog

### VideoIdent 9.7.16 & eID 3.5.8 - (1st October 2026)

### 🚀 Improvements

- **VIP SDK**: Improve R8/proguard optimization
- **VIP SDK**: Improve the reconnection after a network loss on agent call

---

### 🐞 Fixes
- **VIP SDK**: Fix crash on VI with camera change on custom steps
- **VIP SDK**: Fix inconsistency on UI when the device is on dark Mode and the customer config force light mode
- **VIP SDK**: Add missing token to the result when RESULT_CODE_FAILED is send
- **VIP SDK**: Fix crash in some edge cases
- **eID SDK**: Fix crash in some edge cases




### VideoIdent 9.7.17 & eID 3.5.9 - (1st December 2026)

### 🚀 Improvements

- **VIP SDK**: Use kotlin lib to load pdf
- **eID SDK**: Use kotlin lib to load pdf
- **eID SDK**: Update Authada to 4.28.1

---

### 🐞 Fixes
- **VIP SDK**: Fix truncated text during agent call
- **eID SDK**: Fix crash in some edge cases


### VideoIdent 9.7.16 & eID 3.5.8 - (1st October 2026)

### 🚀 Improvements

- **VIP SDK**: Improve R8/proguard optimization
- **VIP SDK**: Improve the reconnection after a network loss on agent call

---

### 🐞 Fixes
- **VIP SDK**: Fix crash on VI with camera change on custom steps
- **eID SDK**: Fix crash in some edge cases


### VideoIdent 9.7.15 & eID 3.5.7 - (7 September 2026)

### 🚀 Improvements

- **VIP SDK:** Stability improvements for video calls
- **VIP SDK:** Redirect URL behavior after a completed ident

---

### 🐞 Fixes

-  **eID SDK:** : Send correct failed Reason on back press/gesture. 


### VideoIdent 9.7.14 – (29 July 2026)

### 🚀 Improvements

- **VIP SDK:** Security enhancements and stability improvements


### VideoIdent 9.7.13 & eID 3.5.6 – (9 July 2026)

### 🚀 Improvements

- **VIP SDK:** Extend USER_CANCEL event with cancellation-step field 

---

### 🐞 Fixes

- **VIP SDK:** Fixed multiple minor issues.
- **eID SDK:** Fix ID pictures missing in some cases 


### VideoIdent 9.7.12 - (11th June 2026)

### 🐞 Fixes
- **VIP SDK**: showIDnowLogo configuration handled correctly
- **VIP SDK**: Fixe issue on configuration change with Foldable phone on CQC
- **VIP SDK**: Exit button on waiting screen now working
- **VIP SDK**: Fixes multiple minor issues

### VideoIdent 9.7.11 - (27th May 2026)

### 🚀 Improvements
- **VIP SDK**: Improvements of the document signing flow


### VideoIdent 9.7.10 & eID 3.5.5 - (30th April 2026)

### 🚀 Improvements
- **eID**: BREAKING CHANGE: Authada and Governikus must be added explicitly. MinApiSDK can be set to 26 when using Authada now (28 with Governikus)
- **VIP SDK & eID**: Improve README.md clarity

---

### 🐞 Fixes
- **VIP SDK**: Crash due to race condition in some cases.


### VideoIdent 9.7.9 - (24th April 2026)

### 🚀 Improvements
- **VIP SDK**: Improved connection stability checks during video call setup.
- **VIP SDK**: Add proguard rules to avoid warning when VI only is implemented
- **VIP SDK**: Add missing default string values to avoid warning
- **VIP SDK**: UI when keyboard is displayed


### VideoIdent 9.7.8 & eID 3.5.4 – (02nd April 2026)

### 🚀 Improvements
- **VIP SDK**: Added custom steps feature.
- **VIP SDK**: Multiple improvements and security enhancement.

---

### 🐞 Fixes
- **VIP SDK**: Fixed multiple minor issues.
- **eID**: Fixed PDF viewing issue. 
- **eID**: Fixed 5 digits PIN Hyperlink.  

### VideoIdent 9.7.7 & eID 3.5.3 – (19th February 2026)

### 🚀 Improvements
- **VIP SDK**: Improved performance and reduced slowness during obfuscation. 

---

### 🐞 Fixes
- **VIP SDK & eID**: Fixed issue where the chooser page was displayed when both modules were enabled. 
- **eID**: Fixed NFC scanning issue on Samsung devices. 
- **eID**: Fixed issue when switching between 5-digit and 6-digit PINs. 
- **eID**: Fixed incorrect `Ident ID` when capturing the front side of the ID document. 
- **eID**: Fixed unclickable “Done” button on keyboard. 
- **eID**: Fixed issue with document capture.
- 
### VideoIdent 9.7.6 – (30th January 2026)

### 🚀 Improvements
#### Unified Error Handling Across Platforms
We’ve aligned Android error management with our iOS implementation to ensure clearer, more predictable error codes.  

---

### 🐞 Fixes
#### Consistent “Send Again” and “Confirm” Buttons
Refined the button styles on the *Enter SMS Code* screen to deliver a more consistent and polished user experience.

#### High Call Volume Screen on Android
Resolved an issue where the *High Call Volume* screen was not displaying correctly on some Android devices.

---

### ⚙️ SDK Update (Breaking Change eID)
#### New Brand Always Enabled
The method `IDnowSDK.setNewBrand(Boolean)` has been removed.  
The **“New Brand”** experience is now permanently active in the Android SDK.

> **Action required:**  
> If your integration used this method, please remove any related calls to ensure compatibility.


### VideoIdent 9.7.5

**New Features**
• Android 16 compatibility support
• Enhanced security with improved dTLS management
• Expanded error code handling with standardized error responses across the SDK

**Bug Fixes**
• Resolved obfuscation rule conflict that prevented the use of customization methods

### eID 3.4.6

**Improvements**
• Upgraded camera functionality for improved reliability and performance
• Enhanced service binding management for increased stability

**Bug Fixes**
• Fixed UI issue with button visibility states (hide/show behavior)

### 9.7.4

- Fixed issues with video calls not rendering properly.

### eID 3.4.5
- Upgrade Governikus dependency to latest 2.4.0.
- **Gradle**: useLegacyPackaging is no longer required and needs to be removed to support 16 KB page sizes on Android.

### 9.7.3 & eID 3.4.4

#### eID

- Resolved eID issues with our provider identification flow on Samsung devices running Android 15+.

#### VideoIdent
- Fixed SDK issues related to camera initialization and AlertDialog thread handling.
- Corrected language setup issue preventing proper localization selection.
- Corrected phone number edition when configuration is set to non editable.

### 9.7.2

- Improve dark mode support.

### 9.7.1

- Support PKCS#1 and PKCS#8 private key formats for DTLS.
- Resolved problems with camera initialization.
- Improved obfuscation.

### 9.6.3

- **Note**: VIP sdk is compatible with Android 8 (api 26) only if eID is not used, otherwise Android 9 (api 28) is required.
- We have made the required changes to our SDK to make it compatible with Android's 16 KB page size support requirement.
- We have made minor bug fixes.

### 9.6.2

- We have made minor improvements and fixed eID dependency handling.

### 9.6.1

- We have made minor adjustments to the dTLS implementation that were required for everything to work as expected with new certificates.

### 9.6.0

- We have made technical and UI enhancements to our eID solution to allow users to seamlessly go through the process.
- Please note that as part of this release the minimum supported version for Android has been increased to Android 9 (API Level 28).

### 9.5.1

- **Security**: Improved obfuscation.

### 9.5.0

- **Performance**: Optimized call quality checks.
- **Security**: Improved obfuscation and permissions handling.

### 9.4.1

- **Connectivity**: Fixed issue regarding network connectivity service to improve performance and reduce unnecessary network usage.

### 9.4.0

- **Connectivity**: Resolved service issues on Android 10 & 11 and removed unnecessary permissions.
- **Security**: Fixed security-related issues for better server trust handling.
- **eID**: Fixed eID scanning on some Samsung devices.

### 9.3.0

- **OTP Step**: We have made the required changes to the flow that allow us to control whether or not the OTP step is displayed to the user.

### 9.2.1

- **Bug fixes**: Contains a fix regarding a layout issue on OTP screen. 

### 9.2.0

- **Picture-in-Picture (PiP)**: We have made some minor fixes to the PiP feature that allows users to put the app in the background and still continue to see the agent's video feed. We hope to improve agent-user communication and reduce the chances of WebSocket connection dropping.
- **Enhanced security validation**: To reduce the chances of a Man-in-the-Middle (MITM) attack over TLS, we have implemented an additional layer of validation. This increases the security of the communication channel between the backend and client side.
- **Fixed crashes**: As part of this version we have also identified and fixed some crashes to ensure that users can go through the flow uninterrupted.
- **UI/UX enhancements**: We have made various adjustments to our user interface (UI) and user experience (UX) to ensure users have a consistent experience throughout the flow.
- **Bug fixes**: We regularly test our products to assess areas where there is any room for improvement. We identified some minor bugs and fixed those as part of this release as well.
Minor enhancement for Language Selector feature: We have now made it possible for you to use the language selector feature regardless of whether the Terms and Conditions screen is enabled or not.


### 9.1.3

- In response to an issue that we had noticed as part of v3.0.1 of the eID SDK, we had realized a temporary hack so that users do not get blocked. As part of this version we are releasing the proper fix required to address the eID issue.

### 9.1.2

- We had noticed that the version 3.0.1 of the eID SDK was crashing. As part of this version we have made the required changes to prevent that.

### 9.1.1

- We noticed a minor UI inconsistency while using the Picture-in-Picture (PiP) feature that was released in the last version i.e. v9.1.0. As part of this hotfix we have fixed that UI inconsistency.

### 9.1.0


- **Picture-in-Picture (PiP)**: We have release the PiP feature that will show the agent's video feed to the user when the user puts the app in the background. The user will continue to see it unless the flow has been explicitly aborted. We are expecting this to improve agent-user communication and reduce the chances of WebSocket connection dropping. Like most features in our SDK, this is a configurable feature and can be enabled/disabled depending on our customers' choosing.
- **Enhanced security validation**: To reduce the chances of a Man-in-the-Middle (MITM) attack over TLS, we have implemented an additional layer of validation. This increases the security of the communication channel between the backend and client side.
- **Fixed crashes**: As part of this version we have also identified and fixed some crashes to ensure that users can go through the flow uninterrupted.
- **UI/UX enhancements**: We have made various adjustments to our user interface (UI) and user experience (UX) to ensure users have a consistent experience throughout the flow.
-**Bug fixes**: We regularly test our products to assess areas where there is any room for improvement. We identified some minor bugs and fixed those as part of this release as well.

### 9.0.1

- As part of this release, we have upgraded the version of Authada library. This is only relevant for customers that are using eID as an identification method.
  
### 9.0.0

**Important:** This version consists of changes made to our SDK to ensure that it is compatible with Android 15. In order for your (host) application to be displayed on PlayStore for Android 15 devices, it is mandatory for it to target API Level 35. As you make the required changes to your application to make it compatible with Android 15, you have to make sure to use v9.0.0 (or above) of our Android SDK.

**In addition to using v9.0.0 of our Android SDK, you also need to add the following line of code in your `build.gradle` files:**

```
android {
  ...
  packagingOptions {
      jniLibs {
        useLegacyPackaging true
      }
  }
}
```

This is needed because even though this version of our Android SDK is compatible with Android 15, it does not yet support the 16KB page sizes. In the future we will release another version where 16KB page sizes will be supported.

**What changes have we made as part of this release?**

* `Kotlin` version upgraded from v1.7.21 to v2.0.20
* `Kotlin JVM` target updated from v1.8 to v17

```
kotlinOptions {
        jvmTarget = '17'
    }
```

* `Java compileOptions` updated from v1.8 to v17

```
compileOptions {
        sourceCompatibility 17
        targetCompatibility 17
    }
``` 
 
* `Gradle` upgraded from v7.5 to v8.6
* `Android Gradle Plugin (AGP)` upgraded from v7.1.3 to v8.4.2
* `Gradle-license-plugin` upgraded from v0.8.91 to v0.9.3
* `OkHttp` upgraded from v4.9.3 to v4.12.0
* `compileSdk`, `buildToolsVersion` and `targetSdk` updated to API level 35
  
### 8.5.0

- **Removed AndroidPdfViewer**: We have replaced the AndroidPdfViewer library with a native implementation. This helps us get rid of an external library and have more control over our product.
- **Name verification screen**: We have introduced a new 'Name Verification' screen at the beginning of the flow. The purpose of this screen is to allow users to verify whether or not the name stored against their identification token matches the name on their identification document.
- **UI/UX enhancements**: We have made various adjustments to our user interface (UI) and user experience (UX) to ensure users have a consistent experience throughout the flow.
- **Bug fixes**: We regularly test our products to assess areas where there is any room for improvement. We identified some minor bugs and fixed those as part of this release.

### 8.4.0

- **UI/UX enhancements**: We have made various adjustments to our user interface (UI) and user experience (UX) to ensure users have a consistent experience throughout the flow.

- **Enhanced security**: We have taken additional steps in order to enhance the overall security of our SDK

- **Bug fixes**: We regularly test our products to assess areas where there is any room for improvement. We identified some minor bugs and fixed those as part of this release.

### 8.3.0

- **UI/UX enhancements**: We have made various adjustments to our user interface (UI) and user experience (UX) to ensure users have a consistent experience throughout the flow.
- **Fixed crashes**: We have also identified and fixed some crashes in the flow to offer our end-users a seamless experience.
- **Enhanced security**: We have taken additional steps in order to enhance the overall security of our SDK
- **Bug fixes**: We regularly test our products to assess areas where there is any room for improvement. We identified some minor bugs and fixed those as part of this release.

### 8.2.0

Bug fix: Ensure that test system works with all test prefixes.

### 8.1.0

- **InstantSign feature:** We have introduced a new feature, InstantSign, that allows users to quickly sign documents online without having the need to go through the identity verification process. In order to make this happen, we will require additional information from customers during Ident-Id creation. This will serve as a much faster eSign solution for AML-compliant customers that have previously stored ident data, and is likely to improve user experience and increase conversions.
- **UX enhancements:** We have made various adjustments to our user interface (UI) and user experience (UX) to ensure users have a seamless experience throughout the flow.
- **Fixed crashes:** We have also identified and fixed some crashes in the flow to offer our end-users a seamless experience.
- **Enhanced security:** We have taken additional steps in order to enhance the overall security of our SDK
Bug fixes: We regularly test our products to assess areas where there is any room for improvement. We identified some bugs and fixed those as part of this release.

### 7.8.0

- **UX enhancements**: We have made numerous adjustments to our user interface (UI) and user experience (UX) to ensure users have a seamless experience throughout the flow.
Fixed crashes: We have also identified and fixed some crashes in the flow to offer our end-users a seamless experience.
- **Name-matching for eID+QES**: For the eID QES use case, we have introduced an additional check to compare the user's full name specified during Ident ID creation with the full name received from their eID card
- **Enhanced security**: We have taken additional steps in order to enhance the overall security of our SDK

### 7.7.0

- **Language selector feature (v2)**: We have made some modifications to the recently-introduced Language Selector feature in order to ensure that our SaaS customers can also benefit from it.
- **UX enhancements**: We have made numerous adjustments to our user interface (UI) and user experience (UX) to ensure users have a seamless experience throughout the flow.
- **Masking users' PII data**: Given our focus on users' data privacy, we have taken additional steps to partially mask their Personal Identifiable Information (PII) data as it is shared between the server and client side
Replaced the beta version of PDF viewer library with a stable version
- **Fixed crashes**: We have also identified and fixed some crashes in the flow to offer our end-users a seamless experience.
- **Name-matching for eID+QES**: For the eID QES use case, we have introduced an additional check to compare the user's full name specified during Ident ID creation with the full name received from their eID card

### 7.5.0.1

- **Fixed crashes**: We identified and fixed some crashes in the eSign flow to offer our end-users a seamless experience

### 7.5.0

- **UX enhancements**: We have made numerous adjustments to our user interface (UI) and user experience (UX) to ensure users have a seamless experience throughout the flow
- **Refactoring and improving the codebase**: We have taken various steps to clean up our codebase, which helps us speed up the bug resolution process
- **Fixed crashes**: We have also identified and fixed some crashes in the flow to offer our end-users a seamless experience
- **Enhanced security**: We have taken additional steps in order to enhance the overall security of our SDK

### 7.4.1

- **Fixed crashes**: We have also identified and fixed some crashes in the flow to offer our end-users a seamless experience
- **UI/UX enhancements**: We have made many adjustments to our user interface (UI) and user experience (UX) to ensure users don't have any trouble going through the flow

### 7.4.0

- **Refactoring and improving the codebase**: We have taken various steps to clean up our code, which makes it easier for us to fix bugs and work on new topics
- **Fixed crashes**: We have also identified and fixed some crashes in the flow to offer our end-users a seamless experience
- **UI/UX enhancements**: We have made many adjustments to our user interface (UI) and user experience (UX) to ensure users don't have any trouble going through the flow

### 7.3.0

- **Seamless video call experience**: We have taken additional steps to ensure our end-users have a seamless video call experience
Enhanced security via dTLS: Given our commitment to data privacy and security, we have taken additional measures to make our SDK even more secure to use. A new method (setDtlsCertificateProvider) has been added in the SDK interface in order to support Datagram Transport Layer Security (dTLS).
- **UI/UX enhancements**: We have made many adjustments to our user interface (UI) and user experience (UX) to ensure you have a seamless experience throughout the flow.
- **Fixed crashes**: We have identified and fixed some crashes to offer our end-users a seamless experience

- **Update eID intermediary certificate**: For our eID solution we have updated the intermediary certificate to match the server certificate

### 7.2.0 

- **Enhanced security via dTLS**: Given our commitment to data privacy and security, we have taken additional measures to make our SDK even more secure to use. A new method (setDtlsCertificateProvider) has been added in the SDK interface in order to support Datagram Transport Layer Security (dTLS).

- **Fixed an App crash issue**: We had observed a few instances where the last version of our Android SDK was crashing on Android devices below Android 10. This issue has been fixed as part of this release.

- **UI/UX enhancements**: We have made some small adjustments to our user interface (UI) and user experience (UX) to ensure users have a seamless experience throughout the flow.

### 7.1.0 

Bug fixes:

- Fixing UI behaviour on showing the phone number instead of the placeholder for a specific flow using the setting setFullSizeModalSmsWindow

### 7.0.0 

<strong>Improvements:</strong>

The WebRTC used by our SDK is using the BouncyCastle library as a third-party dependency. As a result, previously, if the same library was being used on the integrator’s part, the two versions would end up in a conflict. In the past, as a temporary solution to this problem, we had to generate a custom version of our SDK, in order to set BouncyCastle as an external dependency.
Starting with our upcoming version (v7.0.0), we will begin offering a more feasible solution to this problem:
We will be using the custom version of our WebRTC that allows us to set BouncyCastle as an external dependency, without having to provide custom SDKs to our clients that are also using this library. This implies that this dependency will have to be added directly in the app.gradle file of the integrator app’s project.

<strong>Migration Guide:</strong>
- Update reference to IDnow SDK 7.0.0
- Update reference eID SDK to 2.7.1
- Add BouncyCastle libs libs e.g. 1.64 as mentioned here https://github.com/idnow/de.idnow.android/tree/master?tab=readme-ov-file#bouncy-castle, otherwise a ClassNotFoundException will be thrown.

<strong>IMPORTANT:</strong>
- Please refer to this link to see how to integrate this SDK: [https://github.com/idnow/de.idnow.android#how-to-import-the-sdk](https://github.com/idnow/de.idnow.android#how-to-import-the-sdk)


### 6.8.0 

Improvements:

- Android 14 compatibility: In order to proactively ensure that our SDK is compatible with the upcoming Android release i.e. Android 14, we have made the following changes as per instructions specified by Android:
    - Increase compileSdkVersion and targetSdkVersion to 34 in the build configuration file.
    - The minSdkVersion has also been increased to 23 since Android has mentioned that a targetSdkVersion of lower than 23 will not be supported.
    - Declare new permission to use foreground service types.
    
- Language selector feature: We have introduced a new feature that will allow end-users to choose their preferred language of identification at the beginning of the flow. The choice will be offered depending on the language(s) configured for each customer and the languages supported by the IDnow call center. For this feature, we have added a new library: 
implementation 'com.github.murgupluoglu:flagkit-android:1.0.2

Bug fixes:

- The permissions' popup in dark mode was not easily readable for the users. We have made a slight UI adjustment to make it easier for users to read the content.
- Fix for scroll issue: On some devices we noticed that scrolling was not working as expected on the Terms and Conditions screen. This has been fixed to offer users a seamless experience


### 6.8.0-beta1

Android has announced the release of a new upcoming Android version i.e. Android 14. We have made changes to our Android SDK to make it compatible with the Android 14 beta version that is currently available for testing. Our goal is to proactively take all the necessary steps to ensure that our Android SDK is compatible with the upcoming version, Android 14. However, please note that the only time we can claim with certainty that our SDK is compatible with Android 14, is when it has been officially released. Therefore, for now we are uploading a beta SDK version that is compatible with the Android 14 beta version. Once Android officially releases the new version, we will test it against our SDK to check for compatibility and make any changes, if necessary.
The following changes have been made as part of this release:
- Update compileSdkVersion and targetSdkVersion to 34 in the build configuration file
- Declare new permission to use foreground service types

### 6.7.0

- Configurability for the use of Bluetooth devices: We have now made it possible to configure whether end-users are allowed to perform the VideoIdent and/or eSign process, while being connected to a Bluetooth device. This configurability exists on an OS-level.  
- Better control over WebSocket communication: We have enhanced the way we manage WebSocket communication to reduce connectivity issues once the call gets connected to the identification expert.
- Some crashes have also been identified and fixed to offer end-users a seamless experience

### 6.6.0

- Treating the user's PII data with more care: We have introduced a configurable option to hide the user's PII data so that if a user's Ident ID is somehow accessed by someone else, the user's PII data is not exposed
- Fixed various various leading to NullPointerException: We had come across some instances where a NullPointerException was thrown and we have fixed those as part of this release.
- Network logging issue: We have made sure that the logging functionality works as expected i.e. Data is logged based on whether logging is enabled/disabled


### 6.5.0

Changes have been made to the SDK in order to enhance the security of the communication that takes place between the client and SDK


### 6.4.0

- Removed PhotoIdent: PhotoIdent was an identification method that was offered as part of our SDK. However, this identification method is obsolete now and no longer being used by our customers. Therefore, we have removed it to reduce the overall SDK size. This will make the integration process easier for our customers.
- Enhanced security: We have taken some steps to enhance the level of security in our product. These concern the following activities: IDnowForegroundService & NetworkStatusReceiver

### 6.3.0

Improvement:

The host URL for a third-party service provider required for the eID identification process has been updated upon the service provider's request. Previously, this URL had been statically specified inside our SDK. As part of this release, not only have we updated it to the new one, we have also made it configurable, so that in the future any changes can be taken care of without the need for a release.

### 6.2.0

Improvement:

We have upgraded the libraries responsible for enabling the video call in order to offer end-users and identification experts a seamless experience.

### 6.1.5

Improvements:

For the signing process, we allow additional checkboxes to be configured and displayed to the end-user in case our customers have any regulatory requirement to do so

A library that was not required anymore has been removed to ensure it does not cause any unnecessary risk to the SDK and/or our customers' applications that are using our SDK

AndroidX is a major improvement to the original Android Support Library (the latter is no longer maintained). It fully replaces the Support Library by providing feature parity and new libraries. Therefore, we have migrated to AndroidX so that our customers that are also looking to migrate can do so without any difficulty

Bug fixes:

Some clients reported that they were seeing some NullPointerException crashes on Android. These have now been fixed as part of this release

Our SDK contains Lottie animations, which are required in order for the flow to work as expected. In cases where users had the animations setting disabled in their device, the app was crashing. This has been fixed whereby if animations are disabled in the device, then the screens that contain animations will only display the first frame of the animation as a static image - allowing the user to seamlessly continue with the flow

Migration Guide:

Update reference to IDnow SDK to 6.1.5
Update reference eID SDK to 2.5.5


### 6.1.4

Minor UX improvements:

Automatically opening the keypad upon launching the app
Better positioning of animations in VideoIdent Plus
Reduction of the time it takes animations to finish and allow the user to continue

Bug fixes:
We observed an issue with the eID image capture feature with customers with a certain setup. This has been fixed and it is working as expected now

Migration Guide:

Update reference to IDnow SDK to 6.1.4
Update reference eID SDK to 2.5.4

### 6.1.3

Changes:

- Improved user experience, enhanced security and support for customer requests

Migration Guide:

Update reference to IDnow SDK to 6.1.0 Update reference eID SDK to 2.5.3

### 6.1.2

Changes:

- Implement a mechanism to avoid the clean up of host app files while using the IDnow SDK

Migration Guide:

Update reference to IDnow SDK to 6.1.0 Update reference eID SDK to 2.5.3

### 6.1.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

Update reference to IDnow SDK to 6.1.0 Update reference eID SDK to 2.5.3


### 6.1.0

Changes:

- Minor improvements & bugfixes
- Upgrade to retrofit 2.9.0

Migration Guide:

Update reference to IDnow SDK to 6.1.0 Update reference eID SDK to 2.5.3

### 6.0.0

Changes:

- Upgrade to Liveswitch.

Migration Guide:

Update reference to IDnow SDK to 6.0.0 Update reference eID SDK to 2.5.1

### 5.3.0

Changes:

- Minor improvements & bugfixes
- Support Android 13

Migration Guide:

Update reference to IDnow SDK to 5.3.0
Update reference eID SDK to 2.5.3

### 5.2.0

Changes:

- Minor improvements & bugfixes

Migration Guide:

Update reference to IDnow SDK to 5.2.0
Update reference eID SDK to 2.5.1

### 5.1.12

Changes:

- Show/Hide IDnow Logo via customer config.
- Minor improvements and bug fixes.
Migration Guide:

- Update reference to IDnow SDK to 5.1.12
- Update reference eID SDK to 2.5.0

### 5.1.11

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.1.11
- Update reference to eID SDK to 2.4.0
### 5.1.10

Changes:

- Lottie upgrade to 5.1.1
- eID standalone via customer config 

Migration Guide:

- Update reference to IDnow SDK to 5.1.8

### 5.1.8

Changes:

- Updating customised waiting screen
- Updating dependencies
- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.1.8

### 5.1.7

Changes:

- Support specific camera resolution
- Add more info for the client
- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.1.7

### 5.1.5

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.1.5

### 5.1.3

Changes:

- Minor improvements & bugfixes

- Add a new feature "wallet expired"

Migration Guide:

- Update reference to IDnow SDK to 5.1.3

### 5.1.2

Changes:

- Minor improvements & bugfixes

- Maintenance - API level 31

Migration Guide:

- Update reference to IDnow SDK to 5.1.2

### 5.1.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.1.1

### 5.1.0

Changes:

- Minor improvements & bugfixes
- eID QES feature

Migration Guide:

- Update reference to IDnow SDK to 5.1.0

### 5.0.12.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.12.1

### 5.0.12

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.12

### 5.0.11.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.11.1


### 5.0.11

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.11

### 5.0.9

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.9

### 5.0.8

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.8

### 5.0.7.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.7.1

### 5.0.7

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.7

### 5.0.6

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.6

### 5.0.5.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.5.1

### 5.0.5

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.5

### 5.0.3

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.3

### 5.0.2

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.2

### 5.0.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.1

### 5.0.0

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 5.0.0

### 4.5.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.5.1

### 4.5.0

Changes:

- Dark mode support
- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.5.0

### 4.4.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.4.1

### 4.4.0

Changes:

- Minor improvements & bugfixes
- IDnow rebranding

Migration Guide:

- Update reference to IDnow SDK to 4.4.0

### 4.3.4

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.3.4

### 4.3.3

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.3.3

### 4.3.2

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.3.2

### 4.3.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.3.1

### 4.3.0

Changes:

- Video Ident Plus new feature

Migration Guide:

- Update reference to IDnow SDK to 4.3.0

### 4.2.3

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.2.3

### 4.2.2

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.2.2

### 4.2.1

Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.2.1
- Update reference to eID IDnow SDK 1.0.2 "de.idnow.android.eid:idnow-android-eid-sdk:1.0.2"
### 4.2.0

Changes:

- EID new feature.

Migration Guide:

- Update reference to IDnow SDK 4.2.0
- Add IDnow eID SDK 1.0.0 "de.idnow.android.eid:idnow-android-eid-sdk:1.0.0"

### 4.1.6
Changes:

- Minor improvements & bugfixes
- Update library libphonenumber to 8.10.9

Migration Guide:

- Update reference to IDnow SDK to 4.1.6

### 4.1.5
Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.1.5

### 4.1.4
Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.1.4

### 4.1.3
Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.1.3

### 4.1.2
Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.1.2

### 4.1.1
Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.1.1

### 4.1.0
Changes:

- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.1.0

### 4.0.0
Changes:

- Migrate to Icelink 3
- Minor improvements & bugfixes

Migration Guide:

- Update reference to IDnow SDK to 4.0.0

### 3.22.1
Changes:

- Update the way how to import SDK

Migration Guide:

- Update reference to IDnow SDK to 3.22.1 (dependency: de.idnow.sdk:idnow-android-sdk:3.22.1 )

### 3.22.0
Changes:

- Added waiting screens.
- Minor improvements & bugfixes

Migration Guide:
- New dependency added: androidx.constraintlayout:constraintlayout:1.1.3
- New dependency added: me.relex:circleindicator:1.3.2
- Update reference to IDnow SDK to 3.22.0

### 3.21.1
Changes:

- Minor improvements & bugfixes

Migration Guide:
- Update reference to IDnow SDK to 3.21.1

### 3.21.0
Changes:

- Minor improvements & bugfixes

Migration Guide:
- Update reference to IDnow SDK to 3.21.0

### 3.20.0
Changes:
- Added possibility to use Sentry logging
- Minor improvements & bugfixes

Migration Guide:
- New dependency added: io.sentry:sentry-android:1.7.16
- Update reference to IDnow SDK to 3.20.0

### 3.19.1
Changes:
- Fix for 64-bit support

Migration Guide:
- Update reference to IDnow SDK to 3.19.1

### 3.19.0
Changes:
- Enabled 64-bit support
- Disabled support for x86 architecture
- Minor bugfixes & improvements

Migration Guide:
- Update reference to IDnow SDK to 3.19.0

### 3.18.0
Changes:
- Wallet
- New languages
- Minor bugfixes & improvements

Migration Guide:
- Update reference to IDnow SDK to 3.18.0

### 3.17.1
Migration Guide:
- Update reference to IDnow SDK to 3.17.1

Bugfixes:
- Minor bugfixes

### 3.17.0
Migration Guide:
- Update reference to IDnow SDK to 3.17.0
- Change minSdkVersion to 21
- Update okhttp3 dependency to 3.12.1

Bugfixes:
- Minor bugfixes & improvements

### 3.16.2
Migration Guide:
- Update reference to IDnow SDK to 3.16.2

Bugfixes:
- Fixed callback parameter
- Minor bugfixes

### 3.16.1
Migration Guide:
- Update reference to IDnow SDK to 3.16.1

Bugfixes:
- Fixed callbacks to hostapp

### 3.16.0
Migration Guide:
- Update reference to IDnow SDK to 3.16.0

Bugfixes:
- minor bugfixes

### 3.15.0
Migration Guide:
- Update reference to IDnow SDK to 3.15.0

Improvements:
- removed SMS permission
- minor improvements

Bugfixes:
- minor bugfixes

### 3.14.0
Migration Guide:
- Update reference to IDnow SDK to 3.14.0

Improvements:
- minor improvements

### 3.13.0
Migration Guide:
- Update reference to IDnow SDK to 3.13.0

Improvements:
- minor improvements

Bugfixes:
- minor bugfixes

### 3.12.0
Migration Guide:
- Update reference to IDnow SDK to 3.12.0

Improvements:
- minor improvements

Bugfixes:
- minor bugfixes

### 3.11.0
Migration Guide:
- Update reference to IDnow SDK to 3.11.0

Improvements:
- document validation
- reduced image sizes

Bugfixes:
- minor bugfixes

### 3.10.1
Migration Guide:
- Update reference to IDnow SDK to 3.10.1

Bugfixes:
- minor bugfixes


### 3.10.0
Migration Guide:
- Update reference to IDnow SDK to 3.10.0
- Please see updated dependencies

Bugfixes:
- minor bugfixes


### 3.9.2
Migration Guide:
- Update reference to IDnow SDK to 3.9.2

Bugfixes:
- minor bugfixes


### 3.9.0
Improvements:
- Now supporting Russian and Chinese

Migration Guide:
- Update reference to IDnow SDK to 3.9.0

Bugfixes:
- minor bugfixes


### 3.4.4
Improvements
- textual changes
- dynamic gtu and privacy policy links

Bugfixes
- fixes a problem with the navigation after the user has finished an ident
- other small bugfixes

Migration Guide
- Update reference to IDnow SDK to 3.4.4


### 3.4.0
Improvements
- Sends foreground/background state to the backend
- provides a positioning rectangle during id card front and backside steps
- improves the user interface during the call

Bugfixes
- adds missing translations
- minor bugfixes

Migration Guide
- Update reference to IDnow SDK to 3.4.0

### 3.3.0
Improvements
- Support for qualified signatures in switzerland
- Improved support for the waiting queue
- Added possibility to control the focus from the agent side

Bugfixes
- Made some fixed to the proguard definition
- minor bugfixes

Migration Guide
- Update reference to IDnow SDK to 3.3.0
- Update the proguard definition if necessary

### 3.2.1
Improvements
- removed not needed file write permission
- updated OkHttp to 3.8.1 

Bugfixes
- minor bugfixes

Migration Guide
- Update reference to IDnow SDK to 3.2.1 and to OkHttp 3.8.1

### 3.2.0
Improvements
- Added support for Android 4.3 (VideoIdent only) / Android 4.4
- Improved network stability

Bugfixes
- fixed lock of audio resources (microphone/speakers)

Migration Guide
- Update reference to IDnow SDK to 3.2.0 in your dependencies

### 3.1.3
Improvements
- Support for larger DTLS serverside keys

Bugfixes
- Fixed not correct handling of closing longpolling websocket connections

### 3.1.2
Improvements
- Added support for portugese

Bugfixes
- Correctly handle case of server certificate mismatch in case that certificate pinning is used

Migration Guide:
- Update reference to IDnow SDK to 3.1.2 in your dependencies

### 3.1.1
Improvements
- Added support for waiting list

Bugfixes
- Fixed wrong translations on success screen

Migration Guide:
- Update reference to IDnow SDK to 3.1.1 in your dependencies

### 3.0.0
Improvementes:
- custom client certificate
- server certificate pinning
- reduced overall size of the SDK (OpenTok is not included anymore)
- Removed Eclipse support

Migration Guide:
- Update reference to IDnow SDK to 3.0.0 in your dependencies
- Remove build dependency of OpenTok (compile 'com.opentok.android:opentok-android-sdk:2.9.+')
- Remove "http://tokbox.bintray.com/maven" from maven repositories

### 2.11.2
Bugfixes:
- Fixed audio problems on certain ARM64 Samsung devices
- Fixed problem where audio settings would persist after closing the app
- Fixed audio problem where volume was not correctly adjusted sometimes if headsets are plugged in

Migration Guide:
- Audio is now played in MODE_IN_COMMUNICATION instead of MODE_NORMAL
- Update reference to IDnow SDK to 2.11.2 in your dependencies

### 2.11.0
Improvements:
- Added interface to use custom DTLS certificates for the WebRTC connection
- Improved reconnect behavior in case the server is unavailable for any reason

Migration Guide:
- Update reference to IDnow SDK to 2.11.0 in your dependencies

### 2.10.0

Improvements:
- Added ability to send ident code also by email (configurable, not active by default)

Migration Guide:
- Update reference to IDnow SDK to 2.10.0 in your dependencies

### 2.9.0

Improvements:
- Show the current position in the queue and the estimated waiting time

Migration Guide:
- Update reference to IDnow SDK to 2.9.0 in your dependencies

### 2.8.2

Improvements:
- Improved images sizes for high-resoltion cameras
- Added dedicated support for arm64-v8a to reflect new library loading from Android 6

Bugfixes
- Fixed a crash under Android 7 and Arm64

Migration Guide:
- Update reference to IDnow SDK to 2.8.2 in your dependencies
- Removed x86_64 architecture
- Added arm64-v8a

### 2.8.0

Improvements:
- Added support for text chat between user and agent
- Improved behaviour of the reconnect screen if connection is lost
- Upgraded Tokbox to version 2.9.x
- Use Tokbox directly from maven repository, it has now been removed as static aar

Bugs:
- Fixed race condition which could result in broken image uploads

Migration Guide:
- Add the following entry to the repositories in your build.gradle:
```
maven { url  "http://tokbox.bintray.com/maven" }
```
- Add the following entry to your dependencies:
```
compile 'com.opentok.android:opentok-android-sdk:2.9.+'
```
- Update reference to IDnow SDK to 2.8.0 in your dependencies

### 2.7.0

Improvements
- Switched to OkHttp for websockets which increased speed and stability
- Updated proguard rules for OkHttp
- Gson updated to 2.4

### 2.6.1

Bugfixes
- Fixed a rare crash when initializing the camera using the IDnow videoserver

### 2.6.0

Bugfixes
- Correctly applied custom colors also for certain popups
- Improved connection handling of the initial websocket
- Fixed crash related to VP8 encoding
- Fixed performance problems when performing severals idents in a row
- Better echo cancellation

### 2.5.0

Improvements
- Added support for spatial and temporal resampling of the video stream
- Better handling slow STUN requests
- Prevent parallel uploading of images for faster uploads
- Return success if user aborts on the goodbye screen instead of failure
- Sample mobile number is now "e.g. 0176123..."

Bugfixes
- Fixed crash on some devices when switch from back to front camera
- Fixed bug where audio was not reconnected if user temporarily lost connection

### 2.4.0

Improvements:
- Added jailbreak / rooting detection
- Better wording for Ident-ID

Bugs:
- Fixed focus problem with Samsung devices
- Fixed problems with new google keyboard

### 2.3.2

Improvements:
- Better candidate gathering over slow connections

#### 2.3.1

Improvements
- Handling additional cases of packet loss during video chat

Bugfixes
- Fixed problem uploading images on Android 5.x and Samsung S5 devices

#### 2.3.0

Improvements
- Better handling of connection loss during the video chat
- Logging now enabled by default. Call IDnowSDK.disableLogging() to disable logging
- Removed Jackson dependency

Bugfixes
- Removed app_name string from SDK

#### 2.2.0

Improvements
- Dont allow screenshots during identification due to security considerations
- Success and failure redirects now support custom fields
- Better handling of volume controls of headset plugged in
- During check data, half of the screen is not covered anymore
- Support for swiss environment
- Possibility to change the example mobile number
- Additional customization options: color of proceed_button_text, branded dialogs, color of video_subscriber_border_color and more

Bugfixes
- Fixed wrong SSL certificate validation

#### 2.1.0

Improvements
- Added echo cancellation
