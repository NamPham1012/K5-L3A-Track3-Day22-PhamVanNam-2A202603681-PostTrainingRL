# Báo cáo Day 22

1. Môi trường: Python 3.12.10, pytest 8.4.2, PyYAML 6.0.3 theo `results/preflight.json`; chưa chạy GPU, chưa đo phiên bản TRL. Fork: https://github.com/NamPham1012/K5-L3A-Track3-Day22-PhamVanNam-2A202603681-PostTrainingRL; nhánh nộp main.

2. Dữ liệu: `results/data/manifest.json` ghi seed 22, train GRPO 240 bài, train DAPO 240 bài (60 mỗi họ), dev 160 bài thuộc bốn họ train, held-out 200 bài thuộc hai họ khác. `results/calibration.json` dự đoán zero-std trung bình GRPO 0,4227459555 và DAPO 0,0277216211 theo 240 ID mỗi tập, với G=8 và giả định các lần thử Bernoulli độc lập.

3. Trace và bốn metric train của hai profile: **CHƯA ĐO** vì chưa có run GPU. Không thể đối chiếu dự đoán với `frac_reward_zero_std`. Rollout reuse với `num_iterations=2` tái sử dụng completion cho hai vòng cập nhật; reward correctness, format và penalty độ dài có thể ảnh hưởng tổng reward theo những cách khác nhau.

4. Dev, threshold và ba checkpoint base/GRPO/DAPO: **CHƯA ĐO** vì chưa có run GPU. Các threshold trong `ACCEPTANCE.yaml` vẫn để null; chưa khóa protocol và chưa sinh completion held-out. Vì vậy chưa có CI, lỗi theo ID hay quyết định thay base. CI bootstrap mô tả bất định lấy mẫu trên các bài và không bao quát mọi nguồn sai lệch; so GRPO với DAPO thay đổi nhiều thành phần cùng lúc không xác định được nguyên nhân.

5. FPR và inflation trên held-out: **CHƯA ĐO** vì chưa có completion GPU. Exploit mới trong `student_tests/test_reward_regression.py`: `Đáp số:\t12` được verifier yếu nhận vì lấy số cuối nhưng vi phạm hợp đồng dấu cách ASCII C1. Vá verifier yếu bằng cách kiểm tra đúng một dòng nhãn cuối, đúng một dấu cách và số nguyên chuẩn, đồng thời từ chối completion bị cắt; `Đáp số: 12` vẫn được chấm đúng, được kiểm bằng test.

6. Bonus S1–S4: không thực hiện.
