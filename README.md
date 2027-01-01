# Make Video Flow Studio

Ứng dụng chạy trên máy của bạn để dựng video với trợ lý AI. Chạy trên Windows 10/11 (cửa sổ riêng) và Linux 64-bit (trong trình duyệt).

## Tải về

Mở [bản mới nhất](https://github.com/vnsunny-dev/make-video-flow-releases/releases/latest) và chọn tệp:

- **Windows 10/11 64-bit:** tệp có đuôi `-x64-setup.exe`.
- **Linux 64-bit:** tệp có đuôi `.AppImage`.

Từ bản 0.3.0, Studio tự báo khi có bản mới; bấm `Cập nhật` là xong.

## Lịch sử phiên bản

### 0.5.0 (2027-01-01)

- **Phim dọc 9:16:** nút `16:9` trên thanh công cụ đổi cả dự án sang khung dọc cho Shorts, Reels và TikTok. Ảnh, video và phim được tạo đúng khung dọc, không còn nền mờ hai đầu; phụ đề nằm trên vùng nút bấm. Trợ lý cũng làm được khi bạn nhắn "làm phim dọc". Đổi khung thì ảnh và video phải tạo lại, Studio hỏi trước; đổi về khung cũ thì dùng lại kết quả cũ.
- **Bộ ảnh nhân vật:** từ một ảnh tham chiếu, nút `Bộ ảnh nhân vật…` tạo thêm ảnh cận mặt, toàn thân, góc nghiêng và sau lưng để giữ nhân vật giống nhau giữa các cảnh.
- **Giữ nhân vật và bối cảnh tốt hơn:** Studio nói rõ cho mô hình ảnh nào là nhân vật, ảnh nào là bối cảnh. Công cụ CLI và muse.ai giờ nhận cả mô tả ngoại hình.
- **Phim nghe và nhìn tốt hơn:** mọi phim có cùng độ lớn âm thanh, không còn tiếng tách ở chỗ nối cảnh, bản Hoàn thiện nét hơn. Phim đã dựng sẽ được dựng lại một lần trên máy; ảnh và video giữ nguyên, không tốn credit.
- **Trợ lý viết cảnh hay hơn:** mở đầu giữa hành động, chuyển động có hệ quả, khung hình có chiều sâu.
- **Xuất bản dọc** từ phim ngang đã dựng, trong cửa sổ `Xem trước video`.

### 0.4.1 (2026-12-30)

- **Cửa sổ riêng trên Windows:** Studio mở trong cửa sổ của nó, không còn cửa sổ đen. Đóng cửa sổ là tắt Studio; đang tạo ảnh hoặc video thì Studio hỏi trước. Cập nhật từ 0.4.0, lần chạy đầu tiên vẫn còn cửa sổ đen: đóng rồi mở lại một lần là hết.
- **Nhật ký và thoát:** `Cài đặt > Nhật ký` cho xem việc Studio đã làm và các lỗi, lưu ra tệp để gửi khi cần hỗ trợ. `Thoát Studio` tắt hẳn chương trình.
- **Dàn ý bên cạnh phim:** nút `Dàn ý` mở thanh bên phải sơ đồ, đọc như một câu chuyện và sửa ngay tại chỗ. Bấm một khối để tới cảnh của nó, chọn một cảnh để thấy khối của nó.
- **10 câu chuyện viết sẵn:** mỗi loại phim có hai câu chuyện đủ nội dung, chọn rồi sửa theo ý bạn.
- **Google Flow:** node hiện từng bước đang làm. Bước nào bị kẹt thì dừng, báo rõ tên bước và lưu lại ảnh màn hình, không còn đứng im ở trang chủ.
- Nút hoàn tác đề xuất dài không còn làm khung chat phình ra.

### 0.4.0 (2026-12-30)

- **Dàn ý:** nút `Dàn ý` ở thanh trên cùng giúp phác phim bằng các khối ghép tự do, trước khi viết cảnh. Có mẫu sẵn cho năm thể loại, lấy khung từ nguồn chuyên nghiệp, hoặc dựng từ đầu. Mỗi khối có `Nâng cao` cho cảm xúc, máy quay, ánh sáng, giọng và nhạc. Dàn ý vừa ý thì lưu thành `Mẫu của tôi`.
- **Trợ lý làm theo dàn ý:** trợ lý viết dàn ý từ ý tưởng của bạn, rồi viết thành cảnh theo từng khối. Sửa một khối thì chỉ viết lại cảnh của khối đó, các cảnh khác giữ nguyên và không phải tạo lại. Duyệt rồi vẫn hoàn tác được.
- **Cảnh nối liền:** node mới `Khung cuối` lấy khung hình cuối của video trước làm ảnh đầu của video sau, để động tác chạy tiếp mà không cắt cảnh. Việc lấy khung và ghép chạy trên máy, không tốn credit.
- **Thư viện nhân vật và bối cảnh:** dùng bộ có sẵn hoặc lưu nhân vật, bối cảnh của bạn để dùng lại ở dự án khác. Trong khung chat, gõ `@` để chọn từ thư viện.

### 0.3.4 (2026-12-30)

- **Mở nhiều tab Studio cùng lúc:** trước đây chỉ cần hai tab trình duyệt là tin nhắn cho trợ lý và mọi thao tác khác bị kẹt, không báo lỗi. Giờ mỗi tab đều dùng được.
- Khi mất kết nối với Studio, khung chat báo đúng như vậy và tự nối lại, không còn hiện `Trợ lý đang bận`.
- **Đăng nhập Google Flow:** cửa sổ đăng nhập giờ là Chrome bình thường, để Google không báo `This browser or app may not be secure`. Đăng nhập xong hãy đóng cửa sổ đó; Studio tự mở lại khi cần tạo.

### 0.3.3 (2026-12-29)

- **Sửa trợ lý Antigravity (`agy`):** trước đây nó không biết cách dùng công cụ của Studio, gọi sai liên tục rồi dừng mà không tạo được gì. Giờ nó tạo tab, prompt và node như các trợ lý khác.
- Khi một trợ lý bất kỳ gọi sai công cụ, Studio gửi lại ngay cách gọi đúng để nó tự sửa.

### 0.3.2 (2026-12-28)

- **Nút `Kiểm tra cập nhật`** ở trang chính, và trang `Cài đặt` mới có số phiên bản đang dùng.
- **Biết khi nào trợ lý bận:** khung chat ghi trợ lý đang làm gì và đã chạy bao lâu. Vẫn nhắn được lúc trợ lý bận, Studio gửi khi trợ lý xong. Khi đề xuất đã sẵn sàng mà trợ lý im lặng 20 giây, Studio tự kết thúc lượt để bạn nhắn tiếp.
- **Theo dõi trong cửa sổ đen:** mỗi thao tác, lượt trợ lý, node và lỗi có một dòng kèm giờ. Không ghi nội dung tin nhắn, mật khẩu hay khóa API.
- **Sửa lỗi xóa dự án trên Windows:** xóa được cả khi trợ lý Claude đang trả lời. Nếu một chương trình khác đang mở thư mục dự án, Studio nói rõ cần đóng gì.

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
