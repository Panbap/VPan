# VPan — Bộ gõ tiếng Việt

Bộ gõ tiếng Việt **siêu nhẹ (dưới 220 KB)** dành cho Windows — **chạy trực tiếp (portable), không cần cài đặt**, phản hồi nhanh và hầu như không tốn tài nguyên hệ thống.

> **Lưu ý:** Kho lưu trữ này chỉ phân phối bản phát hành chính thức (binary), chưa công khai mã nguồn.

## Điểm nổi bật & Công nghệ

- **Siêu nhẹ & Portable:** File thực thi duy nhất có dung lượng **chưa tới 220 KB**, tải về là chạy ngay, không rác hệ thống, không cần cài đặt.
- **Ngôn ngữ phát triển:** [Rust](https://www.rust-lang.org/) (Edition 2024) — xử lý sự kiện phím nhanh, an toàn bộ nhớ và không phụ thuộc runtime hay thư viện nặng.
- **Tương tác hệ thống:** Gọi trực tiếp Windows API (`windows-sys`) để bắt/điều phối phím mượt mà và duy trì hiệu năng ổn định trên nền.
- **Đóng gói tối ưu:** Nhúng sẵn icon, metadata và manifest Common Controls v6 (`winres`), tối ưu triệt để kích thước bản phát hành.

## Hướng dẫn tải và sử dụng

### Bước 1: Tải file từ Releases
1. Truy cập mục **Releases** ở cột bên phải của trang GitHub này.
2. Tại phiên bản `v1.0.0`, tải file `vpan.exe` (dung lượng < 220 KB).

![Hướng dẫn tải vpan.exe trong mục Releases](./assets/download.png)

### Bước 2: Chạy trực tiếp (không cần cài đặt)
- Mở trực tiếp file `vpan.exe` vừa tải về để khởi động bộ gõ trên khay hệ thống (System Tray).
- Bạn có thể đặt file ở bất kỳ thư mục nào (hoặc copy vào USB để dùng trên máy khác).

![Hướng dẫn chạy trực tiếp vpan.exe](./assets/run.png)

## Kiểm tra an toàn bằng VirusTotal

Các file `.exe` viết bằng Rust chưa ký số (code signing) hoặc tối ưu dung lượng mạnh đôi khi có thể bị Windows Defender hay một số trình diệt virus báo nhầm (false positive). Bạn có thể tự đối chiếu trước khi dùng:

### 1. Xem báo cáo quét trực tiếp
- **[Xem báo cáo VirusTotal cho VPan v1.0.0](https://www.virustotal.com/)** *(thay bằng link báo cáo thật của bản release)*

![Ảnh chụp kết quả quét VirusTotal của vpan.exe](./assets/result.png)

### 2. Tự kiểm tra file đã tải về
1. Truy cập [VirusTotal.com](https://www.virustotal.com/gui/home/upload).
2. Tải lên file `vpan.exe` vừa tải về để kiểm tra kết quả quét.
3. Đối chiếu mã **SHA-256** (nếu có đính kèm ở trang Releases) bằng PowerShell:

```powershell
Get-FileHash .\vpan.exe -Algorithm SHA256
Mã SHA256: de0682ffc2cc3820130837d093c3b278ce9b0f6d1d544fd7c328ee419709b69a
