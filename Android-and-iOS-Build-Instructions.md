# Android Build Instructions

## Prepare your device

1. Enable developer mode on your device
2. Enable USB Debugging
3. Connect your device to your computer with a cable capable of data transfer
4. Set USB for file transfer
5. If prompted trust the connected computer

## Unity Setup

 1. File > Build Settings

 Ensure the platform is set to android, then click switch platform in the bottom right if necessary
 Next to Run Device ensure your device appears in the drop-down menu, otherwise, refresh
 ![image](https://user-images.githubusercontent.com/22335141/198097305-20504001-056e-400b-bd59-fe24d1b15f6b.png)

## Key Store Signing
If building for production/publication, ensure you are building using the registered key store. The key store file along with the password should be provided to you by one of the developers on the team. It is important that this key is not committed to the source code and is kept private.
 
Edit > Project Settings > Player Settings > Publishing Settings
![image](https://user-images.githubusercontent.com/22335141/198098463-e01bcb71-01d3-4c82-9a4c-932ca6d1fc97.png)

If building for test purposes, the debug key will work just fine, simply uncheck Custom Keystore and the game with be signed using the debug key store located at.

```C:\Users\%User%\.android\debug.keystore```

Overwrite this debug.keystore with one that has been registered as an oAuth Client in the google cloud console

If you'd like to generate your own debug key follow the instructions [here](https://codewithandrea.com/articles/keytool-command-not-found-how-to-fix-windows-macos/)

![image](https://user-images.githubusercontent.com/22335141/198098696-0077ab22-a096-4dd6-bfab-e29a339fc18a.png)


## Install Dependencies
In order to build the project correctly, there are a number of dependencies that must be installed on your development machine.

To start, head over to your Unity Hub installation and ensure you have installed Android Build Support both Open JDK and Android SDK & NDK Tools

Installs > selected version > gear icon > Add Modules 
![image](https://user-images.githubusercontent.com/22335141/198099434-37dbd199-fe4a-4ebd-9ab6-7c0442768c84.png)
In order for Unity to leverage these tools we must register their locations as environment variables on your system

![image](https://user-images.githubusercontent.com/22335141/198376518-3e221378-80dc-4ff2-a5b2-c1135ccd5a19.png)

![image](https://user-images.githubusercontent.com/22335141/198376361-1f4788fc-e78e-4b27-aacc-61556aff4444.png)

Set the following Environment Variables

ANDROID_HOME
```C:\Program Files\Unity\Hub\Editor\2021.3.11f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK```

JAVA_HOME
```C:\Program Files\Unity\Hub\Editor\2021.3.11f1\Editor\Data\PlaybackEngines\AndroidPlayer\OpenJDK```

## Google play plugin Dependencies

To install dependencies for the google play games plugin for unity we'll use the sdkmanager cli tool published by android studio.

_There is a graphical interface version of this tool packaged with android studio, however, the names of specific dependencies may differ._

The sdkmanager cli is installed with android build support in your unity editor installation
Simply add the following to the Path to access the cli

```C:\Program Files\Unity\Hub\Editor\2021.3.11f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\tools```

```C:\Program Files\Unity\Hub\Editor\2021.3.11f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\tools\bin```

```C:\Program Files\Unity\Hub\Editor\2021.3.11f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools```

Once the cli has been installed and added to your PATH, open up power shell with administrator priviledges and run ```sdkmanager --list``` to see the packages currently installed on your system.

Note: if you get the 'Could not determine SDK root' error, see the following [stack overflow link](https://stackoverflow.com/questions/65262340/cmdline-tools-could-not-determine-sdk-root)

![image](https://user-images.githubusercontent.com/22335141/198377648-270fd1b2-0fbe-40e0-9ecb-304e252544c5.png)

The plugins readme currently lists the following required dependencies

    Google Play Services (extras;google;google_play_services)
    Android Support Library (now packaged with android X)
    Local Maven repository for Support Libraries (Also known as Android Support Repository) (extras;android;m2repository)
    Google Repository (extras;google;m2repository)
    Android 6.0 (API 23) (this does not affect the min SDK version) (platforms;android-23). 

To install any missing packages, simply use the command below replacing PATH with the path shown in the sdkmanager next to the desired package.

```sdkmanager --install "PATH"```

# iOS Build Instructions
Based on instructions found at https://youtu.be/80-nE7ichvk.

## Required Installations
* Unity Editor (2019 or later)
* Xcode
* Cocoapods

_To install cocoapods type the following command into your Terminal window:_

```sudo gem install cocoapods```

## Build Application

1. Change Build Platform
> File -> Build Settings... -> Platform -> iOS -> Switch Platform
2. Build Application
> File -> Build Settings... -> Platform -> iOS -> Build
> * Enter build name in "Save As:" field
> * Select folder to save build to in "Where:" field
> * Save

<img width="642" alt="Screen Shot 2023-02-03 at 2 25 52 PM" src="https://user-images.githubusercontent.com/55166480/216690709-0a82c936-6bae-4ea9-b9e0-6a058292b4ab.png">

## Sideload Application

1. Open Xcode
> * Navigate to build saved in previous step
> * Open Unity-iPhone.xcodeproj
2. Configure Xcode
> Xcode -> Preferences... -> Accounts
> * Add AppleID account
> Unity-iPhone -> Signing & Capabilites -> Select "Automatically manage signing" -> Select development team
3. Load Application
> * Plug iPhone into computer
> * Trust Computer if prompted
> * Enable Developer Mode
> Settings -> Privacy & Security -> Security -> Developer Mode -> Enable -> Restart
> * Select phone as target device
> * Select "Play Button"
> * Trust developer
> Settings -> General -> VPN & Device Management -> Developer App -> Trust
