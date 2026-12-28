# Make Video Flow Studio

Ứng dụng chạy trên máy của bạn để dựng video với trợ lý AI. Dùng trong trình duyệt, trên Windows 10/11 và Linux 64-bit.

## Tải về

Mở [bản mới nhất](https://github.com/vnsunny-dev/make-video-flow-releases/releases/latest) và chọn tệp:

- **Windows 10/11 64-bit:** tệp có đuôi `-x64-setup.exe`.
- **Linux 64-bit:** tệp có đuôi `.AppImage`.

Từ bản 0.3.0, Studio tự báo khi có bản mới; bấm `Cập nhật` là xong.

## Lịch sử phiên bản

### 0.3.1 (2026-12-28)

- **Google Flow và muse.ai trong bản cài:** thêm ở `AI Client`, bấm `Mở cửa sổ đăng nhập` và đăng nhập một lần. Cần có Google Chrome (trên Windows dùng được cả Edge). Google Flow trừ credit trong tài khoản của bạn.
- **Trợ lý Antigravity trên Windows:** cài `agy` là chọn được. Trước mỗi lượt, Studio thử bộ lọc công cụ và chỉ chạy khi bộ lọc hoạt động.

### 0.3.0 (2026-12-28)

- **Đăng nhập:** phải đăng nhập bằng email và mật khẩu do quản trị viên cấp. Mất mạng vẫn dùng được 7 ngày. Dự án và khóa API vẫn nằm trên máy.
- **Chọn trợ lý AI:** chọn Claude, Antigravity (`agy`) hoặc một dịch vụ qua API như DeepSeek, và chọn mô hình. Trợ lý chưa cài thì báo không khả dụng; chưa đăng nhập thì đăng nhập ngay trong Studio.
- **Tự cập nhật:** Studio báo khi có bản mới; bấm `Cập nhật` để tải, cài và mở lại. Bản mới không chạy được thì tự quay về bản cũ.
- Cần cài tay bản này một lần, vì các bản trước chưa biết tự cập nhật.

### 0.2.0 (2026-12-28)

- **Bản cài cho Windows 10/11:** kèm sẵn FFmpeg, không cần quyền quản trị.
- Sửa lỗi nhận nhầm cổng đang trống là đang bận khi mở Studio trên Windows.

### 0.1.0 (2026-12-26)

- **Bản cài đầu tiên cho Linux** (AppImage), kèm sẵn FFmpeg, bấm là mở.
- Dựng video bằng sơ đồ node: kịch bản, ảnh, giọng đọc, phụ đề, nhạc, chuyển cảnh và ghép phim.
- Khung trò chuyện với trợ lý để viết kịch bản, chia cảnh và chỉnh sơ đồ; làm phim dài theo chương.
- Tạo ảnh và video qua nhiều dịch vụ AI, gồm Google Flow (chỉ khi chạy từ mã nguồn).
