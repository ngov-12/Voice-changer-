# Đổi giọng Hifami — mã nguồn thử nghiệm

Đây là dự án Android Kotlin tối giản để thử giao diện chọn preset và nghe lại âm thanh micro với thay đổi cao độ đơn giản.

## Giới hạn quan trọng
- Đây **không phải MOD Hifami**, không sửa APK Hifami và không đưa âm thanh đã đổi vào micro của Hifami.
- Android thường không cho ứng dụng thứ ba thay thế trực tiếp luồng micro của ứng dụng khác.
- Bộ xử lý hiện tại chỉ đổi cao độ bằng nội suy mẫu, không phải chuyển đổi giọng nam/nữ bằng AI; có thể làm giọng nhanh/chậm và nghe không tự nhiên.
- Dùng tai nghe khi thử để tránh tiếng loa vọng ngược vào micro.
- Mã nguồn là bản khởi đầu, cần kiểm thử trên thiết bị thật.

## Mở dự án
1. Cài Android Studio trên máy tính.
2. Giải nén thư mục dự án.
3. Android Studio > Open > chọn thư mục `HifamiVoiceChanger`.
4. Chờ Gradle đồng bộ.
5. Kết nối điện thoại Android bật USB debugging hoặc chạy trên máy ảo.
6. Nhấn Run.

## Yêu cầu
- Android Studio bản hỗ trợ Android Gradle Plugin 8.7.x.
- JDK 17.
- Android SDK 35.

## Hướng phát triển tiếp
Muốn chuyển đổi giọng tự nhiên hơn cần mô hình voice-conversion chạy trên thiết bị, tối ưu độ trễ và giấy phép sử dụng phù hợp. Việc định tuyến âm thanh vào Hifami cần được Hifami/Android hỗ trợ chính thức; không thể bảo đảm bằng ứng dụng thông thường.
