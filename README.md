# SpinxBook desktop

Bộ cài SpinxBook cho macOS và Windows. Mã nguồn nằm ở repo `spinxbook`; repo này chỉ chứa các bản phát hành.

## Tải về

| Hệ điều hành | Tệp |
| --- | --- |
| macOS 11 trở lên (Apple silicon và Intel) | [SpinxBook-macOS.dmg](https://github.com/lvphuong/spinxbook-releases/releases/latest/download/SpinxBook-macOS.dmg) |
| Windows 10/11 x64 | [SpinxBook-Windows-x64.zip](https://github.com/lvphuong/spinxbook-releases/releases/latest/download/SpinxBook-Windows-x64.zip) |

Xem mọi phiên bản ở [Releases](https://github.com/lvphuong/spinxbook-releases/releases).

## Cài đặt

**macOS.** Mở tệp `.dmg`, kéo SpinxBook vào thư mục Applications. Ứng dụng chưa được Apple công chứng, nên lần mở đầu tiên macOS sẽ chặn. Vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, bấm **Vẫn mở** ở dòng nhắc SpinxBook.

**Windows.** Giải nén tệp `.zip` vào một thư mục bạn có quyền ghi (ví dụ `Documents\SpinxBook`), rồi chạy `SpinxBook.exe`. Nếu SmartScreen cảnh báo, chọn **Thông tin thêm → Vẫn chạy**. Ứng dụng dùng Microsoft Edge WebView2, có sẵn trên Windows 10 và 11.

Sách và cài đặt lưu ở `~/.spinxbook/studio.sqlite3` (Windows: `%USERPROFILE%\.spinxbook\studio.sqlite3`) và giữ nguyên khi cập nhật.

## Tự cập nhật

Ứng dụng kiểm tra `latest.json` của bản phát hành mới nhất khi mở và mỗi 6 giờ. Khi có bản mới, thanh bên hiện **Có bản X.Y.Z**. Bấm vào để xem ghi chú và **Cập nhật và khởi động lại**.

Mỗi mục trong `latest.json` được ký Ed25519 bằng khóa phát hành. Ứng dụng chỉ cài khi chữ ký khớp khóa công khai nhúng sẵn và tệp tải về khớp mã SHA-256 trong bản kê. Một bản phát hành có các tệp:

| Tệp | Dùng cho |
| --- | --- |
| `SpinxBook-macOS.dmg` | Người dùng cài lần đầu trên macOS |
| `SpinxBook-macOS.app.zip` | Trình tự cập nhật trên macOS |
| `SpinxBook-Windows-x64.zip` | Cài lần đầu và tự cập nhật trên Windows |
| `latest.json` | Bản kê phiên bản đã ký |
