<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud eKYC iOS SDK: Camera, face and ID card capture for eKYC screens in iOS apps"></p>

# HiTechCloud eKYC iOS SDK

**English** · [Tiếng Việt](README.vi.md)

Integration guide and demo app for the HITECHCLOUD_EKYC framework on iOS. The framework shows the camera, finds a face or an ID card, tells the app when the picture is good enough and returns the image. App developers need iOS 12.1 or newer, Swift 5 and the framework file, which is **not in this repository**: ask HiTechCloud for it.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-ekyc-ios-sdk-en.pptx), [PDF](docs/presentation/hitechcloud-ekyc-ios-sdk-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the framework does: Camera preview; Face and liveness; ID documents; Capture and alignment"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Permission → Preview → Detection → Valid image"></p>

## Requirements

- iOS 12.1 or newer, Swift 5.0 or newer, a device with a camera
- `HITECHCLOUD_EKYC.framework`. The file is not in this repository; ask HiTechCloud (support@hitechcloud.vn) for it
- GoogleMLKit/FaceDetection 2.1.0, TensorFlowLiteSwift 2.5.0 and OpenCV2 4.3.0, or newer versions allowed by the Podfile below

## Supported documents

Front and back side of:

- 9-digit and 12-digit People's Identity Card
- Citizen Identity Card, with or without chip
- Electronic Citizen Identity Card

The VNeID QR code is recognised too.

## Installation

1. Add the libraries with CocoaPods, or add their `.framework` files by hand:

   ```ruby
   target 'YourApp' do
     use_frameworks!

     pod 'GoogleMLKit/FaceDetection', '~> 2.1.0'
     pod 'TensorFlowLiteSwift', '~> 2.5.0'
     pod 'OpenCV2', '~> 4.3.0'
   end
   ```

2. In Xcode open Project > Target > General and add `HITECHCLOUD_EKYC.framework` with **Embed & Sign**.
3. Add `NSCameraUsageDescription` (Privacy: Camera Usage Description) to `Info.plist` and explain why the app needs the camera.

## How to use it

1. Import `HITECHCLOUD_EKYC` and `AVFoundation`.
2. Create `HITECHCLOUDEKYC` with the frame of the preview and the frame the face or card must fit into.
3. Set `isType` to `.face` or `.idCard`, choose the camera and set the delegates `HITECHCLOUDEKYCCameraDelegate`, `HITECHCLOUDEKYCFaceDetectorDelegate` or `HITECHCLOUDEKYCIdCardDetectorDelegate`.
4. Start the session when the view loads, stop it when the view disappears.

Turn `showDebug` off in the version you ship.

## Face capture

```swift
import UIKit
import HITECHCLOUD_EKYC
import AVFoundation

class FaceDetectorVC: UIViewController {

  @IBOutlet weak var cameraView: UIView!
  @IBOutlet weak var correctView: UIImageView!
  @IBOutlet weak var imageCropView: UIImageView!

  var camera: HITECHCLOUDEKYC?

  override func viewDidLoad() {
    super.viewDidLoad()
    camera = HITECHCLOUDEKYC.init(frameCameraPreview: self.cameraView.bounds, frameCorrect: self.correctView.frame)
    if let camera = self.camera {
      self.cameraView.addSubview(camera.cameraPreview)
    }
    self.cameraView.bringSubviewToFront(self.correctView)
    self.cameraView.bringSubviewToFront(self.imageCropView)

    // Set Delegate
    camera?.cameraDelegate = self
    camera?.faceDetectorDelegate = self

    //Set Type
    camera?.isType = .face

    //Show debug view
    camera?.showDebug = true

    //Position
    camera?.cameraPosition = .front

    // Start camera session
    camera?.startSession()
  }

  override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    // Restart session - restart the camera if it was previously paused
    self.camera?.restartSession()
  }

  override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    // Pause camera session - pause the camera if needed
    self.camera?.stopSession()
  }
}
```

Camera events:

```swift
extension FaceDetectorVC: HITECHCLOUDEKYCCameraDelegate {

  /// User denied camera permission
  func cameraPermissionCameraDenied(status: AVAuthorizationStatus) {
  }

  // Camera started successfully
  func cameraDidStart() {
  }

  /// Camera session failed to start
  func cameraDidFail(error: LocalizedError) {
  }

  /// Camera position changed
  func cameraChangePosition(newPosision: AVCaptureDevice.Position) {
  }
}
```

Results. The method is called for every frame with a face, so set a flag once you have a good image:

```swift
extension FaceDetectorVC: HITECHCLOUDEKYCFaceDetectorDelegate {
  /// Result: valid reports whether a face was detected and
  /// the conditions (looking straight ahead, no head tilt) are met
  func faceDetectionResult(valid: Bool, image: UIImage?) {
    // This method is still called every time a face is received
    // Set a flag when an image is received to stop running this block as needed
    DispatchQueue.main.async {
      self.correctView.image = self.correctView.image?.withRenderingMode(.alwaysTemplate)
      self.correctView.tintColor = valid ? UIColor.green : UIColor.red
    }

    if let imageResult = image, valid {
      // Image received
      // flag
    }
  }
}
```

## ID card capture

```swift
import UIKit
import HITECHCLOUD_EKYC
import AVFoundation

class IdCardDetectorVC: UIViewController {

  @IBOutlet weak var cameraView: UIView!
  @IBOutlet weak var correctView: UIImageView!

  var camera: HITECHCLOUDEKYC?

  override func viewDidLoad() {
    super.viewDidLoad()
    camera = HITECHCLOUDEKYC.init(frameCameraPreview: self.cameraView.bounds, frameCorrect: self.correctView.frame)
    if let camera = self.camera {
      self.cameraView.addSubview(camera.cameraPreview)
    }

    self.cameraView.bringSubviewToFront(self.correctView)

    // Set Delegate
    camera?.cameraDelegate = self
    camera?.idCardDetectorDelegate = self

    // Set Type
    camera?.isType = .idCard

    // Show debug view
    camera?.showDebug = true

    // Position
    camera?.cameraPosition = .back

    // Start camera session
    camera?.startSession()
  }

  override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    // Restart session - restart the camera if it was previously paused
    self.camera?.restartSession()
  }

  override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    // Pause camera session - pause the camera if needed
    self.camera?.stopSession()
  }
}
```

Results:

```swift
extension IdCardDetectorVC: HITECHCLOUDEKYCIdCardDetectorDelegate {
  func idCardDetectionResult(valid: Bool, result: IdCardResult?) {
    // This method is still called every time an ID card is received
    // Set a flag when an image is received to stop running this block as needed
    DispatchQueue.main.async {
      self.correctView.image = self.correctView.image?.withRenderingMode(.alwaysTemplate)
      self.correctView.tintColor = valid ? UIColor.green : UIColor.red
    }
    if let result = result, valid {
      let type: IdCardType = result.type
      let image: UIImage = result.image
      // Data received
      //flag
    }
  }
}
```

## Demo app

`DemoHITECHCLOUD-EKYC` contains both screens (`FaceDetectorVC`, `IdCardDetectorVC`). Run `pod install`, add the framework and start it on a real device. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

The source in this repository is available for non-commercial use, see [LICENSE](LICENSE). GoogleMLKit, TensorFlow Lite and OpenCV keep their own licences.

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
