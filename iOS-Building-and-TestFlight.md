# Overview
Currently, the game is only being distributed to players via Apple's TestFlight application. Every 90 days, a new build must be uploaded to TestFlight to keep the game available to players at all times. Since new builds must go through a review process once uploaded to TestFlight, the process outlined in this document should be performed at least 2 days in advance. If there are no changes to the codebase, you should be able to reuse an existing iOS build and upload that to TestFlight using a new version number (This has not been tested as of Nov 29, 2023). If there are changes to the game, you will have to create a new iOS build from the Unity Editor and then upload that to TestFlight.

**__An Apple MacBook device will be needed for this process.__**

# iOS Build Instructions
Based on instructions found at https://youtu.be/80-nE7ichvk.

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
> Xcode -> Preferences... -> Accounts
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
Based on instructions found at https://youtu.be/6VuLukGpNv8?si=wQIPydrrApp3GSie.

## Managing TestFlight Configurations

## Upload Builds

## How to play (For test users)

## Internal Testers

## External Testers