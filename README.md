# Lilith Companion

**Nhân vật đồng hành trên desktop (desktop companion): Lilith đứng ở góc màn hình, trò chuyện bằng Claude API, để ý mình đang làm gì và tự bắt chuyện.** Làm bằng Godot 4 trên Linux Mint.

![Lilith tự bắt chuyện và gợi ý nút trả lời](images/01-tu-bat-chuyen.png)

> **Dự án fan-made, dùng cá nhân để học Godot.** Nhân vật Lilith, hình ảnh, giọng nói và lời thoại gốc thuộc về
> **Nino Games** (*The NOexistenceN of Lilith*). Tài nguyên của game chỉ nằm trên máy mình, không phân phối kèm dự án.

## Lilith làm được gì

- **Trò chuyện:** gõ câu hỏi, Lilith trả lời đúng tính cách nhân vật (Claude API với system prompt là hồ sơ tính cách).
- **Nhớ lâu dài:** sau mỗi cuộc trò chuyện, AI tóm tắt điều đáng nhớ (sở thích, dự án, ngày thi...) vào ghi chú để lần sau nhắc lại.
- **Cảm xúc:** câu trả lời được gắn nhãn cảm xúc, Lilith đổi nét mặt, làm động tác và phát giọng hợp với cảm xúc đó.
- **Để ý máy tính:** biết mình đang dùng ứng dụng gì, nghe nhạc gì, đang họp hay không; báo pin yếu, RAM gần đầy, mất mạng, file tải xong.
- **Chủ động:** báo giờ, nhắc đứng dậy, nhắc đi ngủ khi khuya, tự bắt chuyện kèm nút trả lời nhanh, lệnh `/hẹn` để hẹn giờ.
- **Tương tác bằng chuột:** kéo thả (Lilith lơ lửng rồi đáp đất), xoa đầu, chạm đầu/má, lăn chuột để phóng to/thu nhỏ.
- **Cài đặt:** cửa sổ 5 thẻ, đổi là áp dụng ngay và được lưu lại; có thẻ **Riêng tư** để tắt việc đọc tiêu đề cửa sổ.

## Phần kỹ thuật đáng chú ý

| Vấn đề | Cách giải quyết |
|---|---|
| Nhân vật đứng trên desktop mà không che việc đang làm | Cửa sổ Godot trong suốt, không viền, luôn nằm trên cùng; chỉ vùng có nhân vật và bong bóng chat mới nhận chuột |
| Đọc thông tin hệ thống mà nhân vật không bị khựng | Gọi các lệnh có sẵn của Linux (`xprop`, `wmctrl`, `gdbus`, `pactl`) trên **luồng nền**, xong mới trả kết quả về luồng chính. Thiếu lệnh nào thì tính năng đó tự tắt |
| AI nghĩ ra câu mới nhưng giọng nói phải có sẵn | Cho AI gắn nhãn cảm xúc vào mỗi câu, rồi chọn đoạn giọng có cùng cảm xúc |
| Trí nhớ dài hạn mà không lưu thông tin nhạy cảm | Prompt tóm tắt riêng, có danh sách **không được ghi**: mật khẩu, API key, số thẻ, địa chỉ nhà, số điện thoại |
| Chi phí gọi API | Dùng model nhỏ (Claude Haiku); các cảnh hỏi-đáp có sẵn chạy hoàn toàn trên máy, không tốn API |
| Bật/tắt nhanh bằng phím tắt hệ điều hành | Script shell gửi lệnh qua **UDP** tới cổng app đang nghe; app chưa chạy thì script mở app |
| Hoạt ảnh nhân vật | Công cụ riêng (JavaScript) dựng các khung hình từ dữ liệu hoạt ảnh Spine, rồi ghép thành sprite cho Godot |

## Quy mô

- Khoảng **8.900 dòng GDScript** trong 29 script, **43 commit**.
- Làm theo lộ trình từng bước: cửa sổ → nhân vật → bong bóng chat → gọi AI → phản ứng theo hoàn cảnh → giọng nói và trí nhớ → các tính năng mở rộng.

## Mình làm việc với AI thế nào

Dự án dùng AI coding tool (Claude Code) để viết code. Vai trò của mình: chọn tính năng và thứ tự làm, mô tả cách nhân vật phải cư xử, dùng thử hằng ngày trên máy thật và đưa góp ý để sửa tiếp.

## Công nghệ

Godot 4 · GDScript · Claude API · Linux (X11: xprop, wmctrl, gdbus, pactl) · Python · JavaScript (Spine runtime)
