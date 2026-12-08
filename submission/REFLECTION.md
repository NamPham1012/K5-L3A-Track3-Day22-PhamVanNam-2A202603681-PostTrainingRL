# Phản tư Day 22

1. Với p=0,95 và G=8, xác suất zero-std là 0,95⁸ + 0,05⁸ ≈ 0,6634204. Mọi reward bằng nhau nên advantage bằng 0 và gradient phần policy bằng 0 khi beta=0. Log GPU để so sánh: **CHƯA ĐO**.

2. Chưa thể xác định điểm tăng do format hay correctness vì **CHƯA ĐO** GPU. Tính P(đúng | đạt C1) bằng số completion đúng chia số completion đạt C1, ghi rõ mẫu số.

3. pass@1 đo xác suất thành công một mẫu, còn pass@4 đo khả năng có ít nhất một mẫu thành công trong bốn mẫu. Phân phối xác suất đúng theo bài và entropy khi sampling có thể làm hai bảng xếp hạng khác nhau; bảng GPU **CHƯA ĐO**.

4. CI DAPO − GRPO **CHƯA ĐO**. Với delta độc lập theo bài và độ lệch chuẩn mẫu s, sai số chuẩn xấp xỉ s/√200; để biên CI 95% khoảng 0,03 cần n ≈ (1,96s/0,03)². Đây là xấp xỉ và giả định các bài độc lập; phân tầng, phương sai và tương quan phải được ước lượng từ dữ liệu.

5. Thay đổi đồng thời dữ liệu, loss, clip, mask và reward chỉ cho phép so sánh hai gói cấu hình, không quy được nguyên nhân cho một thành phần. Trên dev, giữ nguyên seed và cấu hình khác, thay một thành phần mỗi lần, lặp seed và so paired metrics.

6. Theo dõi FPR của verifier yếu, chênh lệch weak–strict, format, truncation và correctness được kiểm chứng độc lập. Reward train tăng có thể là khai thác lỗi verifier chứ không phải giải đúng.

7. RLVR phù hợp bài có đáp án kiểm chứng tự động như số học; SFT dùng cặp đầu vào–đáp án mẫu đáng tin; DPO dùng các cặp câu trả lời được con người hoặc hệ thống xếp hạng ưu tiên khi khó định nghĩa reward chính xác.
