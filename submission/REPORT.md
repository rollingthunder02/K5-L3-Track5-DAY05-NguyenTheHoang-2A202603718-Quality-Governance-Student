# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trong results/gate.json (hold.order_diffs), đơn O-1042 ở Silver là 240.000 VND, nhưng ở ứng viên naive là 480.000 VND do cộng lặp bản ghi replay; vì vậy hệ thống trả HOLD (GROUP_MISMATCH) và giữ nguyên con trỏ gold-prev. Q01: 32 / 4.054 lỗi (FAIL, ERROR → HOLD)

  
Q02: 8 / 2.000 lỗi (FAIL, ERROR → HOLD)

  
Q03: 9 / 4.252 lỗi (FAIL, ERROR → QUARANTINE)

  
Q04: 27 / 4.252 lỗi (FAIL, ERROR → QUARANTINE)

  
Q05: 162 / 4.090 lỗi (FAIL, WARN → WARN)

  
Q06: 60 / 4.252 đơn vị trễ hạn (PASS theo ngưỡng, WARN → PASS), tổng lô intake_action = HOLD, late_receipt_notice = WARN.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Trong results/quarantine.jsonl (dòng 73, rule_id = "Q01"), sự kiện orders:0:816 (raw_ref = order_events.jsonl#L817) ứng với đơn O-00141, source_seq = 2, status = "paid", amount_vnd = 261.500. Bản ghi này qua được Q04 vì 261500 là số nguyên không âm và paid hợp lệ, nhưng bị Q01 bắt vì data/integration/payments_ledger.csv (dòng 291) ghi O-00141,2,261000 (lệch 500 VND). Kết luận validity chưa đủ để bảo đảm accuracy và nêu nguồn đối chứng độc lập ngoài hệ thống.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Trong results/ci/summary.json, ca minor_rename bị BLOCK với reason BREAKING_REQUIRES_MAJOR vì đổi status → order_status tạo 2 thay đổi BREAKING (REMOVE và ADD) nhưng chỉ tăng minor. major_unapproved: BLOCK, reason = MISSING_CONSUMER_APPROVAL (fixture_check = SKIPPED)

  
major_approved: PASS, reason = MIGRATION_VERIFIED (fixture_check = PASS)

A: orders_owner

  
R: orders_steward, platform_custodian

  
C: privacy_officer, revenue_dashboard, cancel_training_set, orders_agent
## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong results/lineage/deck/events.jsonl, normalize_orders có runId = 7924f02e-8cad-5692-bb04-7b3993fccb16. Trong results/lineage/deck/impact.json, coverage = "2/3" vì thiếu cạnh source.orders/status → bronze.order_events/after.status, nên từ source.orders/status chỉ kết luận được POSSIBLE_IMPACT tới serving.orders_agent/order_status. Đường dẫn đầy đủ 4 nút từ results/lineage/deck/impact.json: source.orders/status → bronze.order_events/after.status → silver.orders/status → serving.orders_agent/order_status.
Với 2/3, từ source.orders/status chỉ kết luận được POSSIBLE_IMPACT (trong khi từ bronze xuống serving là CONFIRMED_IMPACT). Cần bổ sung sự kiện START/COMPLETE của job ingest_orders (cạnh source.orders/status → bronze.order_events/after.status) như trong results/lineage/full/impact.json để nâng độ phủ lên 3/3 và xác nhận CONFIRMED_IMPACT.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Trong results/audit.jsonl, req-01 (agent_north, vùng NORTH) được ALLOW (ALLOW_REGION, row_count = 1, 1 lượt SQL), còn req-03 (agent_north yêu cầu SOUTH) bị DENY (REGION_DENIED, row_count = 0, 0 lượt SQL). Kết quả detector từ results/pii.json (precision = 1.0, recall = 1.0, errors = [] — ghi rõ không có lỗi trên tập kiểm thử, và nêu ngắn gọn vai trò của nhãn hợp đồng restricted trong contracts/customers.odcs.yaml khi detector bị bỏ sót ở dữ liệu thực tế).
Đối chiếu pháp lý theo docs/LEGAL_NOTES.md:
Các trường dữ liệu cá nhân cần bảo vệ (Luật 91/2025/QH15 Điều 2 khoản 1 & 11; Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7, 11).
View serving.orders_agent đáp ứng đến đâu (giới hạn cột, lọc vùng, che trường) và giới hạn còn lại (khả năng liên kết qua customer_id / email đã che / mã đơn).
Nguyên tắc lưu trữ & xóa (Luật 91 Điều 3 khoản 2–4, Điều 14 khoản 1 & 3; Nghị định 356 Điều 5, Điều 9 khoản 2 điểm b–c).