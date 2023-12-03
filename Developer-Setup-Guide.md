# Setup Guide
This guide aims to list the platforms and software required to start working on this project.

## Repositories and Project Pages
The following repositories and project management pages are used to manage and deliver this project: \
[Main Repository](https://github.com/UO-DFM/SimCityOttawa) \
[Documentation Repository](https://github.com/UO-DFM/SimCityOttawa-Documentation/wiki) \
[Asset Repository](https://github.com/UO-DFM/SimCityOttawaAssets) \
[GitHub Project Management Page](https://github.com/orgs/UO-DFM/projects/2) \
[Unity Cloud Dashboard](https://cloud.unity.com/home/organizations/3573943062411)

## Loading and Running Project in Unity
VER: 2021.2.12f1
1. Install the Unity game engine (https://unity.com/)
2. In the Unity Hub, where the installer is installed, click on the gear and select "Add Modules"
![image](https://user-images.githubusercontent.com/54994353/154858608-a66fe14a-c2d3-4f96-929e-7290f377209a.png)
3. Select to install the Android and iOS build support modules and install them
![image](https://user-images.githubusercontent.com/54994353/154858663-9ae3ae92-fe15-4d45-858a-991dd59d78d2.png)
4. Clone the [SimCityOttawa repository](https://github.com/UO-DFM/SimCityOttawa/tree/main)
5. In the Unity hub under the Projects tab, select the arrow button next to the Open button and select "Add project from disk"
![image](https://user-images.githubusercontent.com/54994353/154858702-12479bf6-cc4b-4556-b0f4-7fb8c0572659.png)
6. Navigate to where this repository was cloned and select the SimCityOttawa folder 
![image](https://user-images.githubusercontent.com/54994353/154858726-6a7c7353-a4d3-48f7-842a-07eef62f9972.png)
7. Open the project
8. Under the Project tab, navigate to the 'StartScreen' scene under (/Assets/Scenes/UI) and open it
9. Click the play button at the top to run the game.
![image](https://user-images.githubusercontent.com/54994353/154859118-b0e9cce9-01f1-4fbc-8fdc-f96cd8a685d7.png)

## Unity Gaming Services
1. If you do not already have one, create a Unity ID [here](https://id.unity.com/account/new)
2. Navigate to the Unity Cloud and Sign In [here](https://cloud.unity.com/home/login)
3. If you have not already been invited, request from the DFM an invite to the Unity Cloud organization uottawa-dfm
4. Select **Projects** from the menu on the left and select SimCityOttawa
5. Use the Dashboard and corresponding service pages (eg. Cloud Save) to manage the cloud aspects of the game

## Xcode and Apple Developer Account
You can install Xcode through the App Store on your Macbook device. For iOS building and Xcode testing, please refer to the [iOS Building and TestFlight](https://github.com/UO-DFM/SimCityOttawa-Documentation/wiki/iOS-Building-and-TestFlight) page. 

In order to maintain builds for TestFlight, you will require the access to UO-DFM's Apple Developer account (pmodfmapple@gmail.com). 
1. Please contact the administrator of the project for requesting access. 
2. Once you have access to the the Apple account, login to App Store Connect for TestFlight management. (https://appstoreconnect.apple.com/login)
3. Detailed steps for uploading new builds to TestFlight is included in [iOS Building and TestFlight](https://github.com/UO-DFM/SimCityOttawa-Documentation/wiki/iOS-Building-and-TestFlight)