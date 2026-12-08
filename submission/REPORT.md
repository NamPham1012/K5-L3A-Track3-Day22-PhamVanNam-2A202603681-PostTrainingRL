# Báo cáo Day 22

1. Môi trường laptop: Python 3.12.10, pytest 8.4.2, PyYAML 6.0.3 theo `results/preflight.json`. Theo `results/own/manifest.json`, GPU Colab là Tesla T4 fp16, Python 3.13.16, TRL 1.19.0. Fork: https://github.com/NamPham1012/K5-L3A-Track3-Day22-PhamVanNam-2A202603681-PostTrainingRL; nhánh nộp main.

2. Dữ liệu: `results/data/manifest.json` ghi seed 22, train GRPO 240 bài, train DAPO 240 bài (60 mỗi họ), dev 160 bài thuộc bốn họ train, held-out 200 bài thuộc hai họ khác. `results/calibration.json` dự đoán zero-std trung bình GRPO 0,4227459555 và DAPO 0,0277216211 theo 240 ID mỗi tập, với G=8 và giả định các lần thử Bernoulli độc lập.

3. Trung bình 60 dòng log train (`results/own/grpo_log.jsonl`, `results/own/dapo_log.jsonl`): GRPO và DAPO lần lượt có `frac_reward_zero_std` 0,6667 và 0,6213; `completions/clipped_ratio` 0,00104 và 0,00208; entropy 0,1080 và 0,0951; `clip_ratio/region_mean` 0,00183 và 0,00234; tổng reward 1,0035 và 0,9596. Đây là trung bình theo bước, bao gồm rollout reuse, không tương đương trực tiếp dự đoán calibration trước train. `results/trace.json` đối chiếu reward và advantage hai nhóm mỗi profile; `check-run` và CP3 với run own đều đạt.

4. Dev (`results/dev.json`, 160 bài): base/GRPO/DAPO có pass@1 lần lượt 0,55469/0,97500/0,98594, pass@4 0,8125/1/1 và format 0,99375/0,99625/1. Chênh lệch pass@1 GRPO−base là 0,42031 (CI 95% [0,375; 0,4625]), DAPO−base 0,43125 ([0,38594; 0,475]), DAPO−GRPO 0,01094 ([-0,00313; 0,025]); CI ghép cặp bootstrap theo họ, không bao quát mọi sai lệch. Chọn ngưỡng delta pass@1 ≥ 0,05, cận dưới CI > 0, delta pass@4 ≥ 0,03, format ≥ 0,98 và mức giảm mỗi họ ≤ 0,05: yêu cầu cải thiện có ý nghĩa thực tế và bằng chứng dương, đồng thời bảo vệ định dạng và từng họ, với biên dưới mức tăng quan sát trên dev. Held-out và quyết định cuối **CHƯA ĐO**; các cấu hình khác nhau nhiều thành phần nên không suy ra nguyên nhân của từng thành phần.

5. FPR và inflation trên held-out: **CHƯA ĐO** vì chưa có completion GPU. Exploit mới trong `student_tests/test_reward_regression.py`: `Đáp số:\t12` được verifier yếu nhận vì lấy số cuối nhưng vi phạm hợp đồng dấu cách ASCII C1. Vá verifier yếu bằng cách kiểm tra đúng một dòng nhãn cuối, đúng một dấu cách và số nguyên chuẩn, đồng thời từ chối completion bị cắt; `Đáp số: 12` vẫn được chấm đúng, được kiểm bằng test.

6. Bonus S1–S4: không thực hiện.
