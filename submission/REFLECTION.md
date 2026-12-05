# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Sau khi đối chiếu tests/test_cp1_quality.py và docs/CONTRACTS.md, ở truy vấn Q03 (starter/sql/quality.sql) mình đổi từ trim(customer_id) = '' sang regexp_matches(customer_id, '^\s*$') vì trim() mặc định của DuckDB chỉ bỏ dấu cách, không bắt được chuỗi chỉ gồm tab hoặc xuống dòng.|
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector PII hiện dựa trên regex nên không phát hiện được họ tên (full_name) hoặc địa chỉ nhà viết tự do trong delivery_note; khi dữ liệu thực tế có các trường này trong ghi chú, hệ thống sẽ bỏ sót nếu chỉ dựa vào detector mà không có nhãn hợp đồng.|
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Tôi dùng antigravity để giúp triển khai môi trường và gợi ý cách viết TODO, đã tự chạy lại run.py check CP1..CP6, run.py all, evaluate.py|
