<p align="center"><img src="images/banner-en.png" alt="HiTechCloud eKYC iOS SDK"></p>

# HiTechCloud eKYC iOS SDK: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Camera, face and ID card capture for eKYC screens in iOS apps.

Download: [PowerPoint](hitechcloud-ekyc-ios-sdk-en.pptx) · [PDF](hitechcloud-ekyc-ios-sdk-en.pdf)

## Better pictures before they reach the server

| Before | With this project |
| --- | --- |
| Users send blurred or tilted photos | The result is valid only when the face looks straight ahead |
| The user must press the button at the right moment | The card is detected and captured automatically |
| Front and back sides are mixed up | The result says which type of card was found |

## What the framework does

<img src="images/features-en.png" alt="Camera preview; Face and liveness; ID documents; Capture and alignment">

## What happens on the screen

<img src="images/flow-en.png" alt="Permission → Preview → Detection → Valid image">

## What is in the repository

| Part | What it does |
| --- | --- |
| DemoHITECHCLOUD-EKYC/ | Demo app with a face screen and an ID card screen |
| DemoHITECHCLOUD-EKYC.xcodeproj | Xcode project of the demo |
| Podfile | The three libraries the framework depends on |
| HITECHCLOUD_EKYC.framework | Not included; delivered by HiTechCloud |

## Run the demo

1. Install the pods and open the workspace
2. Add the framework and set it to Embed & Sign
3. Run on a real iPhone, because the simulator has no camera

```bash
R=https://github.com/hitechcloudvn/hitechcloud-ekyc-ios-sdk
git clone $R && cd hitechcloud-ekyc-ios-sdk
pod install
open DemoHITECHCLOUD-EKYC.xcworkspace

# In Xcode: Target > General > Frameworks
# add HITECHCLOUD_EKYC.framework, choose "Embed & Sign"
# Info.plist: NSCameraUsageDescription = why you need it
```

## Good to know

- **The framework is separate.** Without HITECHCLOUD_EKYC.framework the demo does not build
- **Images are personal data.** Ask for consent, send them over TLS and delete what you no longer need
- **Licence.** Source available for non-commercial use, see LICENSE

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-ekyc-ios-sdk-en.pdf)
