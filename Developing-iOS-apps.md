This page shows how to get started developing iOS apps for OpenWebRTC. There are basically 3 different kinds of apps: 

* **Native** - Low-level apps that use the OpenWebRTC C API.
* **Hybrid** - Apps that use a combination of native code (Objective-C or Swift) and HTML/JavaScript running in web views.
* **Web** - Web apps use the [WebRTC](http://www.w3.org/2011/04/webrtc/) JavaScript API. These apps can run in [Bowser](https://github.com/EricssonResearch/bowser) and other WebRTC enabled browsers.

The remainder of this page will focus on *native* and *hybrid* apps. If you are developing a web app for Bowser, or have an existing WebRTC web app that you want to run in Bowser, please go to the [Developing for Bowser](https://github.com/EricssonResearch/bowser/wiki/Developing-for-Bowser) page.

# Step 1. Building OpenWebRTC
Before you can add OpenWebRTC to your Xcode project, you need to [build it](https://github.com/EricssonResearch/openwebrtc/wiki/Building-OpenWebRTC).

# Step 2. Adding OpenWebRTC to your project
## Adding framework dependencies
The following `Framework`'s needs to be added to your project:
* CoreMedia.framework
* AssetsLibrary.framework
* AudioToolbox.framework
* AVFoundation.framework
* CoreAudio.framework
* CoreGraphics.framework
* CoreVideo.framework
* JavaScriptCore.framework
* QuartzCore.framework
* GLKit.framework
* VideoToolbox.framework

# Step 3. Native or Hybrid?
