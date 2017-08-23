### Introduction
In this lesson, we’re going to build a sample Unity project to an Android device for testing.

This lesson doesn’t cover building a game for distribution to other devices, or submitting a game to the Google Play Store.

### What you will need
To follow this lesson, you will need:

The latest version of Unity (available [here](https://unity3d.com/get-unity/download))
An Android device running the latest version of Android

### Setting up the Android SDK Tools
The first thing we need to install is the Java Development Kit (known as the JDK).

Go to the [Java Site](http://www.oracle.com/technetwork/java/javase/downloads/index.html) to download the most recent JDK. It’s labelled as "Java Platform (JDK)". Choose the one with the highest version number.
Simply run the installer and follow instructions in the wizard to install it.
Next, we need to install the Android SDK Tools.

Go to the Android Developer site.
Download the Android SDK Tools (also referred to on the site as "the command line tools"), rather than the full download of Android Studio.
Unzip the downloaded file. The resulting directory is the directory that contains the Android SDK Tools.
Put the directory in a memorable, accessible location - you’ll need to tell Unity where this is directory later.
Open the directory that contains the Android SDK Tools, and navigate to **tools**.
Double click the file called **android** to run it.
A popup will appear, showing a list of packages that can be installed. By default, the core packages for building and the package for the latest version of the Android OS are selected.

![](https://github.com/ObjetosInteractivosCENTRO/AndroidInstallation/blob/master/image_3_0.png)


If the device you’re building to runs the latest version of Android, you don’t need to select anything else. If the device you’re building to runs an earlier version of Android, scroll down the list of packages and select the version you need.

Click **Install [x] packages** to start the installation process. You will be prompted to accept the licenses for these packages.
For each package that you wish to install, select the license on the left, select **Accept License**, and then click **Install** to proceed.
A window will appear that shows the progress of the installation. The installation will take some time to complete, so it’s a good time to take a break.

![](https://github.com/ObjetosInteractivosCENTRO/AndroidInstallation/blob/master/build_to_android_4.png)


You may see a popup telling advising you to restart the manager window - if this happens, click **OK**.
When the installation process has completed, close the window.


### Preparing your Unity project for building to Android
We now need to return to Unity and switch platforms so that we can build our game for Android.

Within Unity, open the Build Settings from the top menu (File > Build Settings).
Highlight Android from the list of platforms on the left and choose Switch Platform at the bottom of the window.

![](https://github.com/ObjetosInteractivosCENTRO/AndroidInstallation/blob/master/build_to_android_5.png)


Switching platforms sets the build target of our current project to Android. This means that when we build, Unity will create an .apk file. Switching platforms also forces Unity to reimport all assets in the project. This doesn’t take long on a small project like this, but be aware that on a larger project this may take some time.

Next, we need to enter the bundle identifier for our game. A bundle identifier is a string that identifies an app. It’s written in what is known as reverse-DNS style, following the format com.yourCompanyName.yourGameName. Allowed characters are alphanumeric characters, periods and hyphens. We need to change the bundle identifier from the default setting in order to build.

Open the Player Settings in the Inspector panel (Edit > Project Settings > Player).
Expand the section at the bottom called Other Settings, and enter your chosen bundle identifier where it says Bundle identifier

![](https://github.com/ObjetosInteractivosCENTRO/AndroidInstallation/blob/master/bundle_id.png)

Finally, we need to tell Unity where we installed the Android SDK Tools.

Using the top menu, navigate to **Unity** > **Preferences** (on OSX) or **Edit** > **Preferences** (on Windows).
When the Preferences window opens, navigate to **External Tools**.
Where it says **Android SDK Location**, click **Browse**, navigate to where you put the directory containing Android SDK Tools and click **Choose**.

https://github.com/ObjetosInteractivosCENTRO/AndroidInstallation/blob/master/build_to_android_7.png


### Preparing your Android device
Next, we need to enable developer mode on our Android devices - this gives you access to various options related to building and debugging, and lets you test the game on your device.

On your Android device, navigate to **Settings** > **About phone or Settings** > **About tablet**.
Scroll to the bottom and then tap **Build number** seven times. A popup will appear, confirming that you are now a developer.
Now navigate to **Settings** > **Developer options** > **Debugging and enable USB debugging**.


### Building an Android project using Unity
Now we’re ready to build!

Connect your Android device to your computer using a USB cable.
You may see a prompt asking you to confirm that you wish to enable USB debugging on the device. If so, click **OK**.
In Unity, open the Build Settings from the top menu (**File** > **Build Settings**).
Click** Add Open Scenes** to add the Main scene to the list of scenes that will be built.
Click **Build And Run**.

![](https://github.com/ObjetosInteractivosCENTRO/AndroidInstallation/blob/master/build_to_android_8.png)

You will be prompted to choose where to build your .apk. A good place to do this is in a dedicated builds directory in the root of your project.

Create a directory called "Builds" in the root of your project (not within your Assets directory, but at the same level as it).
Select that directory as the location to build to.
In the text input field marked Save As, enter "Android" and click **Save**.
Unity will now create an .apk file called "Android" in the “Builds” folder, build that file to your device and run it.