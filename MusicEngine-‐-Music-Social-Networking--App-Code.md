# This tutorial is for Windows 10, make sure you have the Windows 10 installed and update to date.
You Can Build Music Streaming App. https://musicengine.top/  from this. (for learning only)
Download Source Code Music Engine File from [Source File.zip](https://github.com/gajendragajur/MusicEngineMusic-Social-Networking-app/blob/main/Source%20File.zip)
Welcome to the Music Engine Music  Social Networking app wiki!

## Installing Android Studio

Visit the web page https://developer.android.com/studio/ and download android studio.

<img width="502" alt="107321156-a2b03500-6ad4-11eb-939b-94d612e02eeb" src="https://github.com/user-attachments/assets/43f615e3-25ff-4847-8d8b-6a2b4687017e">

Please follow the installation instruction, just next and finish the installation.

## Install NodeJS

Visit web page https://nodejs.org/en/ and download NodeJS. Please download for Windows (x64) option Recommended For Most Users (currently 14.17.0 LTS)

Open and install it like a normal software.

# Download the APP source code from codecanyon.com. Extract to the Desktop or any location you like.

Place project file at the Disk C of your computer, the path should like like this C:\Mobile\react-native-music-engine


![120286426-6d7c5c80-c2e8-11eb-8e45-7d7315c8e40d](https://github.com/user-attachments/assets/5c06e4eb-676e-47db-9f92-c24394fcc5e0)



Hold the Keyboard Shift Button then Right click to project folder (same folder with file index.js), then click Open Shell here.


<img width="840" alt="107321551-51547580-6ad5-11eb-9188-0afab7b00f0a" src="https://github.com/user-attachments/assets/ddd7eb37-9f19-4279-82f3-02d90db4ccc3">

Now run this command:

`npm install`


![120286496-7f5dff80-c2e8-11eb-8937-291294f2ed1b](https://github.com/user-attachments/assets/5c57254f-2a8a-4c41-9b44-19848aae08f1)


It should take a while to finish (around 5 minutes).

If you are seeing this, mean you are successfully.

Verify that you see the node_modules folder was created in your project folder.

Use any editor (such as Note editor, Notepad++), to open file engine\app\config\Global.js, and change your API URL:

A`PI_URL: 'https://musicengine.top/api',`

to

`API_URL: 'https://yoursite.top/api',`

Build or assets by type this command in the PowerShell

`npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle`

# Now open Android Studio, Install mission Build tool, make sure you selected Build tool version 28, 28.0.0.3 and 29.0.0.2

<img width="631" alt="107321933-0be47800-6ad6-11eb-9763-f89cfcd9e12d" src="https://github.com/user-attachments/assets/34a5ac57-48ba-444d-99e2-ca35fee7877b">


<img width="666" alt="107322042-464e1500-6ad6-11eb-9953-24cb7ea7cb80" src="https://github.com/user-attachments/assets/bb051713-5d1c-4cb4-b67b-5bd750413ccb">


Now Click to File menu, open the android project (android folder, not the folder contain index.js)

Sync and Build


# MusicEngine ‐ Music Social Networking ios

## Installing dependencies
You will need Node, Watchman, the React Native command line interface, a JDK, and Android Studio.

While you can use any editor of your choice to develop your app, you will need to install Android Studio in order to set up the necessary tooling to build your React Native app for Android.

# Node & Watchman
We recommend installing Node and Watchman using [Homebrew](http://brew.sh/). Run the following commands in a Terminal after installing Homebrew:
!


`brew install node`
`brew install watchman`
If you have already installed Node on your system, make sure it is Node 12 or newer.

Watchman is a tool by Facebook for watching changes in the filesystem. It is highly recommended you install it for better performance.

# Xcode
The easiest way to install Xcode is via the Mac App Store. Installing Xcode will also install the iOS Simulator and all the necessary tools to build your iOS app.

If you have already installed Xcode on your system, make sure it is version 10 or newer.

# Command Line Tools
You will also need to install the Xcode Command Line Tools. Open Xcode, then choose "Preferences..." from the Xcode menu. Go to the Locations panel and install the tools by selecting the most recent version in the Command Line Tools dropdown.

![68747470733a2f2f72656163746e61746976652e6465762f6173736574732f696d616765732f47657474696e675374617274656458636f6465436f6d6d616e644c696e65546f6f6c732d38323539626538643361623835373562656332623731393838313633633835302e706e67](https://github.com/user-attachments/assets/42709c74-dbd1-487d-9675-d6aa071af235)



Installing an iOS Simulator in Xcode# To install a simulator, open Xcode > Preferences... and select the Components tab. Select a simulator with the corresponding version of iOS you wish to use.

# CocoaPods
CocoaPods is built with Ruby and it will be installable with the default Ruby available on macOS. You can use a Ruby Version manager, however we recommend that you use the standard Ruby available on macOS unless you know what you're doing.

Using the default Ruby install will require you to use sudo when installing gems. (This is only an issue for the duration of the gem installation, though.)

``sudo gem install cocoapods``

# Download the APP source code from codecanyon.com. Extract to the Desktop or any location you like.
Open Terminal, cd to project file, run this command:

``npm install``

It should take a while to finish (around 5 minutes).

Use any editor (such as Note editor, Notepad++), to open file engine\app\config\Global.js, and change your API URL:

`API_URL: 'https://musicengine.top/api',`

to

`API_URL: 'https://yoursite.top/api',`

Build or assets by type this command in the PowerShell

`react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle`

Then run `react-native run-ios`

To start the app, or your can open project by xcode and build as normal app.