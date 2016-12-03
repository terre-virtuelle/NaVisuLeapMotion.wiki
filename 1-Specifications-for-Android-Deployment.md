In order to deploy this project onto an android device, some steps are needed.

## ANDROID_HOME

The first thing is the android_home variable. In order to deploy the project, NetBeans need a reference to the android SDK used. 
There is 3 way to actually achieve this:

* an androidSdk property defined under jfxmobile.android in build.gradle
* a gradle property with the name ANDROID_HOME: defined in ~/.gradle/gradle.properties or by passing -PANDROID_HOME to the gradle build (this is the one currently used, therefore: **it has to be changed when the deployment computer changes**)
* a system environment variable with the name ANDROID_HOME (the better one)

For reference, the SDK path might be (for Windows) something like this: C:/Users/username/AppData/Local/Android/sdk

## Build version

In the build.gradle file, on the android field, there is the parameter: compileSdkVersion = 'xx'
This xx represents the version number of the Sdk used (such version shall exist in the ANDROID_HOME folder)

## Connect the portable device

The phone must be connected to the computer, with USB debugging option on (cf. http://www.howtogeek.com/129728/how-to-access-the-developer-options-menu-and-enable-usb-debugging-on-android-4.2/)

## Use NetBeans

This is the final step. Right-click on the project, and select the Task sub-menu, then Android.
There is now several options:

* _android_ will create an Android package (.apk) signed with a debug keystore

* _androidInstall_ installs your Android application the connected Android device 

* _androidRelease_ will create an Android package signed with the configured signingConfig


Simply doing a Run will lauch the app in desktop mode.
