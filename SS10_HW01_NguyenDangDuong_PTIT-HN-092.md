# SS10 - Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

**Họ và tên:** Nguyễn Đăng Dương
**Mã SV:** PTIT-HN-092

---

## Đề bài

**Tình huống:** Viết Đặc tả Logic Thanh toán (Checkout Flow) cho SRS từ Guai-api với 3 phương án tiếp cận:

- **Phương án A:** Mở từng file trong VSCode, dùng Github Copilot Chat giải thích từng đoạn, tự tổng hợp
- **Phương án B:** Dùng Antigravity index toàn bộ workspace, prompt hệ thống tự phân tích và tổng hợp
- **Phương án C:** Copy-paste code vào ChatGPT/Gemini

---

## Đáp án

**Chọn Phương án B** - Sử dụng Antigravity (version 1.23+) với workspace index toàn bộ.

---

## Phân tích

### 1. Lý do chọn Phương án B

- **Index toàn bộ workspace:** Antigravity đọc và hiểu toàn bộ codebase, không bị giới hạn context window như copy-paste thủ công. Với project lớn như Guai-api có Controller, Service, Repository, JWT Security Filter phân tán, việc index toàn bộ cho phép AI nắm được mối liên kết giữa các thành phần.

- **Prompt có cấu trúc rõ ràng:** `"Act as a System Analyst..."` định vị vai trò chuyên gia, yêu cầu đầu ra chuẩn SRS format với Pre-conditions, Main flow, Exceptions - đúng chuẩn tài liệu nghiệp vụ.

- **Không thất thoát ngữ cảnh:** Không cần copy-paste thủ công, AI tự truy xuất các file liên quan thông qua index, giữ được mạch logic xuyên suốt Controller → Service → Repository → Security Filter.

- **Tự động hóa hoàn toàn:** Một lần prompt → nhận ngay bản đặc tả SRS hoàn chỉnh, không cần con người tổng hợp trung gian.

- **Phát huy sức mạnh Session 10:** Công cụ Antigravity được thiết kế để làm việc với codebase lớn, index workspace là tính năng cốt lõi giúp AI "hiểu" toàn bộ dự án thay vì từng đoạn rời rạc.

### 2. Phân tích lỗ hổng/rủi ro của Phương án A

- **Context Loss nghiêm trọng:** Mỗi lần chỉ bôi đen 1 đoạn code → AI không thấy được bức tranh tổng thể. Logic checkout trải dài qua 5+ file, Copilot Chat không thể tự liên kết chúng.

- **Phụ thuộc vào kỹ năng tổng hợp của con người:** Developer phải tự ghép nối các đoạn giải thích → dễ bỏ sót logic liên kết chéo giữa các layer.

- **Tốn thời gian:** Phải thao tác thủ công trên từng file, từng đoạn code.

- **Không đảm bảo tính nhất quán:** Mỗi đoạn được giải thích độc lập → thiếu coherence trong tài liệu SRS cuối cùng.

### 3. Phân tích lỗ hổng/rủi ro của Phương án C

- **Context Window giới hạn:** ChatGPT/Gemini có giới hạn token nhất định (GPT-4 khoảng 8K-128K tùy phiên bản). 5 file Java lớn dễ vượt quá limit → thông tin bị cắt cụt.

- **Không có workspace context:** AI chỉ thấy 5 file được dán vào, không biết cấu trúc tổng thể dự án, không thấy các dependency, config, hoặc base class.

- **Rủi ro bảo mật:** Copy code nội bộ lên web public → lộ mã nguồn, vi phạm chính sách bảo mật doanh nghiệp.

- **Thiếu tính năng index chuyên sâu:** ChatGPT không được thiết kế để phân tích codebase lớn như Antigravity.

- **Sai sót do copy-paste:** Dễ bỏ sót file, copy thiếu đoạn, hoặc dán sai thứ tự.

---

## Kết luận

Phương án B (Antigravity + workspace index) là tối ưu vì tận dụng được sức mạnh index toàn bộ codebase, giữ nguyên vẹn ngữ cảnh xuyên suốt các layer, tự động hóa hoàn toàn quy trình phân tích và xuất ra tài liệu chuẩn SRS format đúng yêu cầu của Session 10.
