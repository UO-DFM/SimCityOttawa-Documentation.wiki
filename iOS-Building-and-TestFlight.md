# Overview
Currently, the game is only being distributed to players via Apple's TestFlight application. Every 90 days, a new build must be uploaded to TestFlight to keep the game available to players at all times. Since new builds must go through a review process once uploaded to TestFlight, the process outlined in this document should be performed a few days in advance. If there are no changes to the codebase, you should be able to reuse an existing iOS build and upload that to TestFlight. If there are changes to the game, you will have to create a new iOS build from the Unity Editor using a new version number and then upload that to TestFlight.

**__An Apple MacBook device will be needed for this process.__**

# iOS Build Instructions
Based on instructions found at https://youtu.be/80-nE7ichvk.

Important: To successfully build the game, you will require admin/owner role to the project for your unity account.

## Required Installations
* Unity Editor (2019 or later)
* Xcode
* Cocoapods

_To install cocoapods type the following command into your Terminal window:_

```sudo gem install cocoapods```

## Build Application
In Unity Editor:

1. Change Build Platform
> File -> Build Settings... -> Platform -> iOS -> Switch Platform
2. Change Version Number
> File -> Build Settings... -> Player Settings...
> * Enter desired version number in "Version" field
> * Close the window
3. Build Application
> File -> Build Settings... -> Platform -> iOS -> Build
> * Enter build name in "Save As:" field
> * Select folder to save build to in "Where:" field
> * Save

<img width="642" alt="Screen Shot 2023-02-03 at 2 25 52 PM" src="https://user-images.githubusercontent.com/55166480/216690709-0a82c936-6bae-4ea9-b9e0-6a058292b4ab.png">

---

# Xcode and TestFlight Uploading

## Open and Run in Xcode

1. Open Xcode
> * Navigate to build folder saved in previous step
> * Open Unity-iPhone.xcodeproj
2. Configure Xcode
> Xcode -> Setting... -> Accounts
> * Add AppleID account
> Unity-iPhone -> Signing & Capabilites -> Select "Automatically manage signing" -> Select development team
3. Load Application (This step is for local testing, skip if uploading to TestFlight)
> * Plug iPhone into computer
> * Trust Computer if prompted
> * Enable Developer Mode 

> Settings -> Privacy & Security -> Security -> Developer Mode -> Enable -> Restart
> * Select phone as target device
> * Select "Play Button"
> * Trust developer

> Settings -> General -> VPN & Device Management -> Developer App -> Trust

## Upload Build to TestFight

Based on instructions found at https://youtu.be/6VuLukGpNv8?si=wQIPydrrApp3GSie.

1. Open Xcode
> Open Existing Project...
> * Navigate to desired build folder
> * Open Unity-iPhone.xcodeproj
2. Sign in to DFM's Apple account
> Xcode -> Setting... -> Accounts
> * Sign in
3. Configure Xcode
> Unity-iPhone -> Signing & Capabilities -> Select "Automatically manage signing" -> Select development team
4. Create and Distribute Archive
> Product -> Archive
> * Wait for build to finish and Archives tab should pop up

> Distribute App -> TestFlight & App Store -> Distribute
> * Wait for upload to be complete
<img width="857" alt="image" src="https://github.com/UO-DFM/SimCityOttawa-Documentation/assets/39708542/9e68605e-0a19-44db-b1af-50abc1a6e636">

## Manage Build in TestFight

1. Login to App Store Connect (https://appstoreconnect.apple.com/)
> My Apps -> SimCityOttawa -> TestFlight
2. Configure Build
> Under Version X.X.X -> Status -> Click 'Manage' -> Select 'None of the algorithms mentioned above' -> Save
<img width="473" alt="image" src="https://github.com/UO-DFM/SimCityOttawa-Documentation/assets/39708542/f5d36979-f915-453e-97c2-020b46c6a7cf">

> Click on the build
> * Add a description for "Test Details"

3. Add tester groups to the build
> Under Version X.X.X -> Groups -> Click plus button
> * Add external tester group
> * Wait for build to be approved for external testing
<img width="660" alt="image" src="https://github.com/UO-DFM/SimCityOttawa-Documentation/assets/39708542/576553ac-7a2d-450a-976c-b5104806f8f8">

## Open Existing Archive Builds

1. Open Xcode
2. Load build
3. Open Archives
> Window -> Organizer
