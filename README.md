# Magic Loader iOS Port — starter build

Đây là **mã nguồn khởi đầu để port**, không phải IPA đã ký/cài được.

## Đã có trong bản này
- Giao diện SwiftUI theo phong cách tối, xanh cyan.
- Chọn nhiều tệp `.zip`, `.mcpack`, `.mcaddon` từ ứng dụng Files.
- Sao chép tệp vào thư mục riêng của app.
- Đọc danh sách mục trong archive bằng ZIPFoundation.
- Nhận diện sơ bộ Bedrock (có `manifest.json`) và Java shader/mod (có `.fsh`, `.vsh`, `shaders/`).
- Lưu thư viện và trạng thái bật/tắt cục bộ.
- Chia sẻ pack qua Share Sheet iOS; ZIP Bedrock được sao chép với đuôi `.mcpack` để thử mở bằng Minecraft.

## Giới hạn hiện tại
- Công tắc chỉ đổi trạng thái trong thư viện app; chưa điều khiển Minecraft.
- Chưa tự động cài pack vào sandbox Minecraft. Nút chia sẻ chỉ chuyển tệp qua Share Sheet; người dùng cần chọn Minecraft nếu iOS hiển thị ứng dụng này.
- Công tắc bật/tắt vẫn chỉ lưu trạng thái trong app; chưa đồng bộ trạng thái kích hoạt của từng world trong Minecraft.
- Java shader như Photon/Iris/OptiFine không tương thích với Minecraft Bedrock trên iOS.
- Không thể tái sử dụng trực tiếp thư viện Android `.so` trong IPA. Phần Android native/hook phải được viết lại cho iOS và các API được phép.
- XAPK đã cung cấp có các thành phần: `com.magicloader.app.apk`, `config.arm64_v8a.apk`, `config.en.apk`, `config.xxxhdpi.apk`. Split ARM64 chứa `libmagicloader_host.so`, nhưng đó là thư viện Android/ARM64, không phải thư viện iOS.

## Mở và build
1. Cần Mac có Xcode 15+.
2. Tạo project mới: iOS > App > SwiftUI.
3. Thêm `MagicLoaderApp.swift` và `ContentView.swift` trong `Sources/MagicLoader` vào project (hoặc thay file App mặc định bằng `MagicLoaderApp.swift`).
4. Trong Xcode: File > Add Package Dependencies, thêm `https://github.com/weichsel/ZIPFoundation` (từ 0.9.19).
5. Chọn iOS 16+ deployment target, thêm signing team, sau đó build lên iPhone.

## Bước tiếp theo để tiến gần bản gốc
1. Hoàn thiện giải nén và xác thực sâu `manifest.json`/UUID/format Bedrock.
2. Kiểm thử nhập qua Share Sheet trên iPhone thật.
3. Bổ sung trang cài đặt đồ họa và hồ sơ cấu hình.
4. Kiểm tra khả năng trao đổi dữ liệu với Minecraft iOS qua các cơ chế iOS công khai. Không cam kết menu nổi trong game nếu Minecraft không cung cấp API hỗ trợ.


## Build IPA bằng iPhone + GitHub Actions (không cần máy Mac riêng)
1. Trên Safari, đăng ký/đăng nhập GitHub.
2. Tạo repository mới, ví dụ `MagicLoader-iOS`. Có thể để Private.
3. Tải ZIP mã nguồn này, giải nén trong ứng dụng Tệp.
4. Upload toàn bộ nội dung thư mục vào repository, giữ nguyên thư mục `.github/workflows/` và file `project.yml`.
5. Mở tab Actions của repository, chọn workflow **Build unsigned iOS IPA**, bấm **Run workflow**.
6. Khi chạy xong, mở lần chạy thành công và tải artifact `MagicLoader-unsigned-IPA`.
7. Giải nén artifact để lấy `MagicLoader-unsigned.ipa`, sau đó thử ký bằng ESign.

Lưu ý: đây là IPA **chưa ký**. ESign cần profile/chứng chỉ hợp lệ tương thích thiết bị. Build thành công không đảm bảo mọi chức năng hoạt động trên Minecraft. Nếu workflow báo lỗi, gửi ảnh/log lỗi để sửa.
