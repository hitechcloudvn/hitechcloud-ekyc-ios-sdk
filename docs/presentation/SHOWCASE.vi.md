<p align="center"><img src="images/banner-vi.png" alt="SDK eKYC HiTechCloud cho iOS"></p>

# Showcase: SDK eKYC HiTechCloud cho iOS

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Camera, chụp khuôn mặt và giấy tờ cho màn hình eKYC trong ứng dụng iOS.

Tải về: [PowerPoint](hitechcloud-ekyc-ios-sdk-vi.pptx) · [PDF](hitechcloud-ekyc-ios-sdk-vi.pdf)

## Ảnh đạt chuẩn trước khi gửi lên máy chủ

| Trước đây | Với dự án này |
| --- | --- |
| Người dùng gửi ảnh mờ hoặc nghiêng | Chỉ hợp lệ khi khuôn mặt nhìn thẳng, không nghiêng |
| Người dùng phải bấm chụp đúng lúc | Tự nhận ra giấy tờ và tự chụp |
| Nhầm mặt trước với mặt sau | Kết quả cho biết loại giấy tờ tìm thấy |

## Framework làm được gì

<img src="images/features-vi.png" alt="Xem trước camera; Khuôn mặt và liveness; Giấy tờ; Chụp và căn ảnh">

## Diễn biến trên màn hình

<img src="images/flow-vi.png" alt="Xin quyền → Xem trước → Nhận diện → Ảnh hợp lệ">

## Trong kho mã có gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| DemoHITECHCLOUD-EKYC/ | Ứng dụng mẫu có màn hình khuôn mặt và giấy tờ |
| DemoHITECHCLOUD-EKYC.xcodeproj | Dự án Xcode của ứng dụng mẫu |
| Podfile | Ba thư viện mà framework cần |
| HITECHCLOUD_EKYC.framework | Không kèm theo; HiTechCloud cung cấp |

## Chạy ứng dụng mẫu

1. Cài pod và mở workspace
2. Thêm framework và chọn Embed & Sign
3. Chạy trên iPhone thật vì máy ảo không có camera

```bash
R=https://github.com/hitechcloudvn/hitechcloud-ekyc-ios-sdk
git clone $R && cd hitechcloud-ekyc-ios-sdk
pod install
open DemoHITECHCLOUD-EKYC.xcworkspace

# In Xcode: Target > General > Frameworks
# add HITECHCLOUD_EKYC.framework, choose "Embed & Sign"
# Info.plist: NSCameraUsageDescription = why you need it
```

## Điều cần biết

- **Framework cấp riêng.** Thiếu HITECHCLOUD_EKYC.framework thì ứng dụng mẫu không build được
- **Ảnh là dữ liệu cá nhân.** Hãy xin đồng ý, gửi qua TLS và xoá khi không còn cần
- **Giấy phép.** Mã nguồn được xem và dùng phi thương mại, xem LICENSE

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-ekyc-ios-sdk-vi.pdf)
