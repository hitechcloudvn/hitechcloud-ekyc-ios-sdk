<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="SDK eKYC HiTechCloud cho iOS: Camera, chụp khuôn mặt và giấy tờ cho màn hình eKYC trong ứng dụng iOS"></p>

# SDK eKYC HiTechCloud cho iOS

[English](README.md) · **Tiếng Việt**

Hướng dẫn tích hợp và ứng dụng mẫu cho framework HITECHCLOUD_EKYC trên iOS. Framework hiện camera, tìm khuôn mặt hoặc giấy tờ, báo cho ứng dụng khi ảnh đạt và trả ảnh về. Lập trình viên cần iOS 12.1 trở lên, Swift 5 và tệp framework; tệp này **không nằm trong kho mã**, hãy liên hệ HiTechCloud để nhận.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-ekyc-ios-sdk-vi.pptx), [PDF](docs/presentation/hitechcloud-ekyc-ios-sdk-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Framework làm được gì: Xem trước camera; Khuôn mặt và liveness; Giấy tờ; Chụp và căn ảnh"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Xin quyền → Xem trước → Nhận diện → Ảnh hợp lệ"></p>

## Yêu cầu

- iOS 12.1 trở lên, Swift 5.0 trở lên, thiết bị có camera
- `HITECHCLOUD_EKYC.framework`. Tệp này không nằm trong kho mã; hãy liên hệ HiTechCloud (support@hitechcloud.vn) để nhận
- GoogleMLKit/FaceDetection 2.1.0, TensorFlowLiteSwift 2.5.0 và OpenCV2 4.3.0, hoặc bản mới hơn trong phạm vi Podfile bên dưới

## Giấy tờ hỗ trợ

Mặt trước và mặt sau của:

- Chứng minh nhân dân 9 số và 12 số
- Căn cước công dân, có hoặc không gắn chip
- Căn cước điện tử

Framework cũng nhận mã QR VNeID.

## Cài đặt

1. Thêm thư viện bằng CocoaPods, hoặc tự thêm các tệp `.framework`:

   ```ruby
   target 'YourApp' do
     use_frameworks!

     pod 'GoogleMLKit/FaceDetection', '~> 2.1.0'
     pod 'TensorFlowLiteSwift', '~> 2.5.0'
     pod 'OpenCV2', '~> 4.3.0'
   end
   ```

2. Trong Xcode, vào Project > Target > General, thêm `HITECHCLOUD_EKYC.framework` và chọn **Embed & Sign**.
3. Thêm `NSCameraUsageDescription` (Privacy: Camera Usage Description) vào `Info.plist` và ghi rõ vì sao ứng dụng cần camera.

## Cách dùng

1. Import `HITECHCLOUD_EKYC` và `AVFoundation`.
2. Tạo `HITECHCLOUDEKYC` với khung xem trước và khung mà khuôn mặt hoặc giấy tờ phải nằm vừa.
3. Đặt `isType` là `.face` hoặc `.idCard`, chọn camera và gán delegate `HITECHCLOUDEKYCCameraDelegate`, `HITECHCLOUDEKYCFaceDetectorDelegate` hoặc `HITECHCLOUDEKYCIdCardDetectorDelegate`.
4. Bắt đầu phiên khi view được tải, dừng khi view biến mất.

Hãy tắt `showDebug` trong bản phát hành.

## Chụp khuôn mặt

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

    //Hiện khung gỡ lỗi
    camera?.showDebug = true

    //Position
    camera?.cameraPosition = .front

    // Bắt đầu phiên camera
    camera?.startSession()
  }

  override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    // Chạy lại camera nếu đang tạm dừng
    self.camera?.restartSession()
  }

  override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    // Tạm dừng camera
    self.camera?.stopSession()
  }
}
```

Sự kiện camera:

```swift
extension FaceDetectorVC: HITECHCLOUDEKYCCameraDelegate {

  /// Người dùng từ chối quyền camera
  func cameraPermissionCameraDenied(status: AVAuthorizationStatus) {
  }

  // Camera đã chạy
  func cameraDidStart() {
  }

  /// Không mở được camera
  func cameraDidFail(error: LocalizedError) {
  }

  /// Đã đổi camera trước/sau
  func cameraChangePosition(newPosision: AVCaptureDevice.Position) {
  }
}
```

Kết quả. Hàm được gọi cho mọi khung hình có khuôn mặt, nên hãy đặt cờ khi đã có ảnh đạt:

```swift
extension FaceDetectorVC: HITECHCLOUDEKYCFaceDetectorDelegate {
  /// valid cho biết đã thấy khuôn mặt và
  /// đạt điều kiện (nhìn thẳng, không nghiêng đầu)
  func faceDetectionResult(valid: Bool, image: UIImage?) {
    // Hàm được gọi mỗi khi thấy khuôn mặt
    // Đặt cờ khi đã có ảnh để không xử lý lặp lại
    DispatchQueue.main.async {
      self.correctView.image = self.correctView.image?.withRenderingMode(.alwaysTemplate)
      self.correctView.tintColor = valid ? UIColor.green : UIColor.red
    }

    if let imageResult = image, valid {
      // Đã nhận ảnh
      // flag
    }
  }
}
```

## Chụp giấy tờ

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

    // Hiện khung gỡ lỗi
    camera?.showDebug = true

    // Position
    camera?.cameraPosition = .back

    // Bắt đầu phiên camera
    camera?.startSession()
  }

  override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    // Chạy lại camera nếu đang tạm dừng
    self.camera?.restartSession()
  }

  override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    // Tạm dừng camera
    self.camera?.stopSession()
  }
}
```

Kết quả:

```swift
extension IdCardDetectorVC: HITECHCLOUDEKYCIdCardDetectorDelegate {
  func idCardDetectionResult(valid: Bool, result: IdCardResult?) {
    // Hàm được gọi mỗi khi thấy giấy tờ
    // Đặt cờ khi đã có ảnh để không xử lý lặp lại
    DispatchQueue.main.async {
      self.correctView.image = self.correctView.image?.withRenderingMode(.alwaysTemplate)
      self.correctView.tintColor = valid ? UIColor.green : UIColor.red
    }
    if let result = result, valid {
      let type: IdCardType = result.type
      let image: UIImage = result.image
      // Đã nhận dữ liệu
      //flag
    }
  }
}
```

## Ứng dụng mẫu

`DemoHITECHCLOUD-EKYC` có cả hai màn hình (`FaceDetectorVC`, `IdCardDetectorVC`). Chạy `pod install`, thêm framework rồi mở trên thiết bị thật. Thay đổi giữa các phiên bản: [CHANGELOG.vi.md](CHANGELOG.vi.md).

## Giấy phép

Mã nguồn trong kho được xem và dùng cho mục đích phi thương mại, xem [LICENSE](LICENSE). GoogleMLKit, TensorFlow Lite và OpenCV theo giấy phép riêng của từng dự án.

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
