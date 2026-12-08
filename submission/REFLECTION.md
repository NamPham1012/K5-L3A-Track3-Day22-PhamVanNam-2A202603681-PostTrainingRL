# Phản tư Day 22

1. Với p=0,95 và G=8, xác suất zero-std là 0,95⁸ + 0,05⁸ ≈ 0,6634204. Mọi reward bằng nhau nên advantage bằng 0 và gradient phần policy bằng 0 khi beta=0. Trung bình theo 60 bước trong log GPU là 0,6667 với GRPO và 0,6213 với DAPO, bao gồm bước dùng lại rollout.

2. Trên dev, tính cả greedy và bốn mẫu mỗi bài, P(đúng | đạt C1) của base là 442/792, GRPO 784/797 và DAPO 791/800 (`results/own/dev.jsonl`). Format rate đã cao từ base; số đo quan sát được không chứng minh nguyên nhân cải thiện.

3. pass@1 đo xác suất thành công một mẫu, còn pass@4 đo khả năng có ít nhất một mẫu thành công trong bốn mẫu. Trên dev, base/GRPO/DAPO lần lượt đạt pass@1 0,55469/0,975/0,98594 và pass@4 0,8125/1/1 (`results/dev.json`); pass@4 hòa giữa hai model RL.

4. CI 95% ghép cặp của DAPO − GRPO trên dev cho pass@1 là [-0,003125; 0,025] (`results/dev.json`), bao gồm 0. Held-out **CHƯA ĐO**. Với delta độc lập theo bài và độ lệch chuẩn mẫu s, sai số chuẩn xấp xỉ s/√200; để biên CI 95% khoảng 0,03 cần n ≈ (1,96s/0,03)². Đây là xấp xỉ và giả định các bài độc lập; phân tầng, phương sai và tương quan phải được ước lượng từ dữ liệu.

5. Thay đổi đồng thời dữ liệu, loss, clip, mask và reward chỉ cho phép so sánh hai gói cấu hình, không quy được nguyên nhân cho một thành phần. Trên dev, giữ nguyên seed và cấu hình khác, thay một thành phần mỗi lần, lặp seed và so paired metrics.

6. Theo dõi FPR của verifier yếu, chênh lệch weak–strict, format, truncation và correctness được kiểm chứng độc lập. Reward train tăng có thể là khai thác lỗi verifier chứ không phải giải đúng.

7. RLVR phù hợp bài có đáp án kiểm chứng tự động như số học; SFT dùng cặp đầu vào–đáp án mẫu đáng tin; DPO dùng các cặp câu trả lời được con người hoặc hệ thống xếp hạng ưu tiên khi khó định nghĩa reward chính xác.
