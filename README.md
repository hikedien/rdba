# rDBA

Ứng dụng quản trị cơ sở dữ liệu cho **Windows** và **macOS**: MySQL, MariaDB, PostgreSQL, SQLite, SQL Server, Oracle, Cassandra, MongoDB và Redis. Kho này chỉ chứa bản phát hành; tải ở mục [Releases](https://github.com/hikedien/rdba/releases/latest).

## Tải bản nào

| File | Dành cho |
|---|---|
| `rDBA-<phiên bản>-windows-x64-setup.exe` | Windows 10/11 64-bit, bản cài đặt. Không cần quyền quản trị; gỡ trong Settings → Apps, kết nối và cài đặt vẫn được giữ |
| `rDBA-<phiên bản>-windows-x64-portable.zip` | Windows 10/11 64-bit, bản portable. Giải nén rồi chạy `rDBA.exe`, không cần cài |
| `rDBA-<phiên bản>-macos-universal.dmg` | macOS 11 trở lên, cả chip Apple và chip Intel. Kéo `rDBA.app` vào Applications |
| `rDBA-<phiên bản>-macos-universal.zip` | macOS, bản portable. Giải nén rồi chạy |

## Chức năng

- **Dễ bắt đầu:** dán link kết nối là form tự điền, có sẵn database mẫu để tập dùng, và lỗi thường gặp được giải thích bằng lời kèm cách xử lý.
- **Lọc và tìm không cần biết SQL:** chọn cột, phép so sánh và giá trị, hoặc gõ chữ để tìm trong mọi cột.
- **Duyệt và sửa dữ liệu** trên lưới, chọn giá trị từ lịch, danh sách hoặc bảng liên quan, dán khối ô từ Excel, hoàn tác và làm lại, sửa cấu trúc bảng, nhập và xuất CSV, Excel, JSON, SQL.
- **Trình soạn SQL:** gợi ý bảng và cột, lọc và tính tổng ngay trên kết quả, vẽ biểu đồ, so hai kết quả, tự commit hoặc rollback bằng tay. Các tab đang viết dở được mở lại ở lần sau.
- **Kế hoạch thực thi** dạng cây, chỉ ra bước tốn kém và cảnh báo; đo thời gian thật trên PostgreSQL, MySQL, MariaDB, SQL Server.
- **Sao lưu, khôi phục**, so sánh cấu trúc và dữ liệu, chép dữ liệu giữa các hệ cơ sở dữ liệu.
- **Báo cáo cho DBA:** truy vấn chậm, phiên chặn nhau, index thừa, dung lượng; biểu đồ trực tiếp của server.
- **Oracle:** nối thẳng không cần Instant Client; gỡ lỗi PL/SQL, biên dịch lại object, xem `DBMS_OUTPUT`.
- **An toàn:** hỏi lại trước câu lệnh xóa hay sửa cả bảng, kết nối chỉ đọc, SSH tunnel, mật khẩu nằm trong kho khóa của hệ điều hành.
- **Trợ lý AI** (tắt sẵn) dùng khóa API của chính bạn, hoặc Ollama chạy trên máy.

## Lần đầu mở app

- **Windows:** app chưa ký số, nên SmartScreen có thể hiện "Windows protected your PC". Bấm **More info** → **Run anyway**.
- **macOS:** app chưa được Apple công chứng (notarize), nên lần đầu mở sẽ bị chặn. Vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống và bấm **Vẫn mở**.

## Cập nhật

Mỗi ngày một lần, app hỏi GitHub xem có bản mới không và chỉ báo cho bạn, không tự tải hay cài. Tắt trong **About**. Kết nối và cài đặt nằm ngoài thư mục app, nên thay bản mới không mất.

## Kiểm tra file tải về

Mỗi bản phát hành có `SHA256SUMS.txt`. So mã băm của file bạn tải:

- Windows (PowerShell): `Get-FileHash .\rDBA-<phiên bản>-windows-x64-setup.exe`
- macOS (Terminal): `shasum -a 256 rDBA-<phiên bản>-macos-universal.dmg`

## Tài khoản và điều khoản

Không cần tài khoản để dùng app. Điều khoản sử dụng: <https://auth.vutbay.net/terms/rdba>.
