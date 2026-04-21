# HƯỚNG DẪN CÀI ĐẶT VÀ KHỞI CHẠY WORKFLOW N8N

Dự án: **Tự động hóa xử lý hình ảnh qua Telegram bằng n8n**

## 1. Giới thiệu chức năng
Workflow này tự động hoá các công việc sau:
- Nhận hình ảnh và yêu cầu chỉnh sửa (dưới dạng caption) từ Telegram Bot.
- Chuyển tiếp hình ảnh và yêu cầu tới **Google Gemini AI** để phân tích.
- Lấy kết quả phân tích, đóng gói thành file văn bản `.txt`.
- Đặt tên file `.txt` bằng đúng nội dung caption yêu cầu ban đầu.
- Tự động tải file kết quả lên thư mục chỉ định trên **Google Drive**.
- Gửi tin nhắn phản hồi báo cáo hoàn tất lại cho người dùng trên Telegram.

## 2. Yêu cầu hệ thống (Prerequisites)
Để chạy được workflow này, bạn cần chuẩn bị:
1. **Nền tảng n8n**: Có thể là n8n Cloud, n8n Desktop, hoặc self-hosted (Local/Docker). 
2. **Tài khoản và Bot Telegram**: Tạo một Bot thông qua [BotFather](https://t.me/BotFather) và lấy `Bot Token`.
3. **Google Gemini API Key**: Lấy API Key miễn phí từ [Google AI Studio](https://aistudio.google.com/).
4. **Google Drive API**: Tạo Project trên Google Cloud Console, bật Google Drive API và lấy thông tin xác thực (OAuth2 hoặc Service Account) có quyền Read/Write.

## 3. Hướng dẫn cài đặt chi tiết

### Bước 3.1: Nhập Workflow vào n8n
1. Mở giao diện ứng dụng n8n.
2. Tại màn hình chính, chọn **Workflows** -> **Add Workflow** (hoặc tạo một workflow mới).
3. Nhấp vào menu bánh răng (biểu tượng Options) ở góc trên bên phải, chọn **Import from File...**
4. Chọn tải lên tệp `workflow.json` có trong thư mục mã nguồn này.
5. Sau khi import thành công, sơ đồ các Node sẽ xuất hiện trên màn hình.

### Bước 3.2: Cấu hình thông tin xác thực (Credentials)
Bạn cần cập nhật lại thông tin tài khoản cho các Node đang bị lỗi (màu đỏ dấu chấm than):

1. **Telegram Trigger & Telegram Reply**: 
   - Nhấp đúp vào Node.
   - Tại mục *Credential to connect with*, chọn **Create New Credential**.
   - Dán `Bot Token` lấy từ Telegram BotFather vào và lưu lại.

2. **Gemini AI API**:
   - Nhấp đúp vào Node `Gemini AI API`.
   - Cấu hình *Header Auth* hoặc *Query Auth* với API Key lấy từ Google AI Studio (Tham số `key` = `YOUR_API_KEY`).

3. **Google Drive Node**:
   - Nhấp đúp vào Node `Google Drive`.
   - Tạo Credential mới: Chọn **Google Drive OAuth2 API**.
   - Cấp quyền cho n8n kết nối với Google Account của bạn.
   - **Lưu ý**: Cần chọn và cấp đủ quyền đọc/ghi file trên Drive. Sau đó cấu hình chọn đúng thư mục lưu trữ mong muốn trong tham số *Folder ID*.

## 4. Hướng dẫn chạy thử nghiệm
1. Sau khi cấu hình xong Credentials, bấm nút **Save** ở góc trên cùng bên phải màn hình.
2. Bật công tắc (Toggle) ở góc trên bên phải sang trạng thái **Active** (Kích hoạt).
3. Mở ứng dụng Telegram, tìm đến Bot của bạn.
4. Gửi một bức ảnh kèm theo một câu lệnh (Caption) bất kỳ (Ví dụ: *"Hãy phân tích những đồ vật có trong bức ảnh này"*).
5. Chờ vài giây để workflow phản hồi tin nhắn thành công, sau đó kiểm tra trong Google Drive để xem file kết quả đã được tạo tự động chưa.

---
