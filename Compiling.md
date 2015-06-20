# Build Instructions For XDA:One

This guide is intended to instruct a new-to-android-development programmer on how to download/compile XDA:One from source code. 

Prerequisites:
  - Ubuntu (although, it will work on other OSes with some minor changes)
  - Command line knowledge
  - Knowledge of git for version control
  - JDK 7.0 or newer and some knowledge of Java fundamentals
  - Android SDK

This tutorial was performed with everything in ~/android/, but you can replace the paths to make it your own.

#### Step 1: Install/Configure Android Development Environment

![Android Studio](http://i.imgur.com/MPl33cC.png)

Download both and Android SDK and Android studio files. Expand the Android SDK and install API 22 (Android 5.0) using ~/android/sdk/tools/android sdk

Expand Android studio into ~/android/android-studio/ and run ./bin/studio.sh which will open the Welcome Wizard.

#### Step 2: Download the XDA:One Source code

Download the source code using the following command:

```
cd ~/android/; git clone git@github.com:xda/XDA-One.git
```

This will set up the files in ~/android/XDA-One.

#### Step 3: Import Project Into Android Studio

Select "Import Project (Eclipse ADT, Gradle, etc)". Our project uses Gradle files for library management. This makes it easier to compile since required libraries are pulled and compiled automatically for use in XDA:One.

![Import Dialog](http://i.imgur.com/oxQgbC6.png)

Select the location ~/android/XDA-One and it will start building Gradle project info.

![Gradle Info](http://i.imgur.com/VXES8id.png)

#### Step 4: Build / Test

To trigger the app build, click 'Build' from the menu and choose 'Generate Signed APK...'. Choose or create a keystore (http://developer.android.com/tools/publishing/app-signing.html#studio). Ensure that you select "debug" as 'Build Type' and "simple" as 'Flavor'. Once you hit 'Finish' Android Studio should be importing the correct libraries in the background and automatically build the app for you.

If all was set up properly, you should have a working APK at ~/android/XDA-One/android/build/outputs/apk/android-basic-debug.apk (or the location you provided in the previous dialog) You can then run it on your attached device, or launch an Android virtual device to test out the app. 