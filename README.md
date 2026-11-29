# PIXELMIND

> *Don't just write code. See how it works.*

PIXELMIND là nền tảng website học lập trình thông qua **trực quan hóa**. Thay vì chỉ đọc code và đoán kết quả, người học nhìn thấy những gì đang diễn ra bên trong chương trình khi nó chạy: biến được tạo và thay đổi như thế nào, luồng thực thi đi qua đâu, điều kiện và vòng lặp hoạt động ra sao.

**Trạng thái:** đang phát triển, hiện ở Stage 0 (thiết lập môi trường). Dự án chưa có bản chạy được.

## Hai module

- **CODE VISION** (ưu tiên phát triển đầu tiên): trực quan hóa quá trình thực thi Python theo từng bước, gồm trình soạn code, chạy từng bước tới/lui, bảng biến, luồng thực thi và console.
- **ALGO LAB** (phát triển sau): trực quan hóa thuật toán sắp xếp, tìm kiếm và một số cấu trúc dữ liệu cơ bản.

## Phạm vi Python (hỗ trợ dần theo cấp độ)

| Cấp | Nội dung |
|---|---|
| Level 1 | Biến, kiểu dữ liệu, `print()`, biểu thức cơ bản |
| Level 2 | Toán tử số học, toán tử so sánh, ép kiểu |
| Level 3 | `if` / `elif` / `else` |
| Level 4 | `for`, `while`, `break` / `continue` |
| Level 5 | Hàm: `def`, tham số, `return` |
| Level 6 | List và xử lý dữ liệu |

MVP tập trung vào Level 1 và Level 2. Cú pháp chưa hỗ trợ sẽ báo lỗi rõ ràng, không chạy sai và không tạo kết quả giả.

## Kiến trúc dự kiến

| Thành phần | Công nghệ | Nơi triển khai |
|---|---|---|
| Frontend | HTML, CSS, JavaScript thuần, SVG | GitHub Pages |
| API và Execution Engine | Python, Flask, `ast` | Hosting Python riêng (chưa chọn) |
| Xác thực và dữ liệu | Supabase (Auth, PostgreSQL, RLS) | Supabase Cloud |

Luồng chính: Frontend gửi code tới Flask API, Execution Engine phân tích và mô phỏng quá trình chạy rồi trả về Execution Trace (JSON), Frontend hiển thị từng bước.

## Nguyên tắc

- Execution Engine là bộ thông dịch thật, không dùng dữ liệu giả hay hardcode.
- Không dùng `exec()` hoặc `eval()` để chạy code người dùng.
- Không đưa secret vào repository. File `.env` thật luôn nằm ngoài Git.
- Ưu tiên độ chính xác giáo dục, bảo mật và khả năng bảo trì.

## Môi trường phát triển

- Python 3.13
- Git
- Visual Studio Code
- Hệ điều hành chính: Windows 11. Thử nghiệm bổ sung trên macOS.

Hướng dẫn cài đặt chi tiết sẽ được bổ sung trong thư mục `docs/`.

## Giấy phép

Chưa chọn giấy phép.