# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên** Phan Trọng Hậu
- **MSSV** 2A202603547
- **Lớp** K5 · L3/L4 · Track2
- **Môi trường kiểm tra** Linux x86_64, Python 3.12.3, NumPy 2.0.2, pytest 8.4.2.
- **Mốc đối chiếu** Commit gốc `928a42e`. Kết quả bên dưới ứng với mã triển khai và log trong cùng commit với báo cáo này.
- **Repo bài nộp** [K5-L3L4-Track2-DAY19-PhanTrongHau-2A202603547-Lakehouse-AI-Data](https://github.com/Phan-Trong-Hau/K5-L3L4-Track2-DAY19-PhanTrongHau-2A202603547-Lakehouse-AI-Data)

## 2. Tóm tắt cách làm

M1 ghim snapshot cùng model, dimension, prompt và index trong run manifest. M2 kiểm tra quyền đọc và ghi qua hai giao diện của engine. M3 quan sát riêng trạng thái hàng, snapshot và file qua ba thao tác bảo trì. M4 dùng hash nội dung để tái sử dụng embedding. M5 dùng thông tin phân vùng để giảm số file phải đọc. S1 kiểm tra khả năng đọc qua hai snapshot sau khi nâng phiên bản bảng.

## 3. Kết quả và bằng chứng

Mã triển khai nằm trong [template.py](../../lab/src/template.py). Lệnh dưới đây kiểm tra lần lượt các mốc, các trường hợp biên và phần stretch. Có thể thêm `-k m1` đến `-k m5` vào lệnh core để chạy riêng một mốc.

```bash
.venv/bin/python lab/tools/check_frozen.py
.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m 'not stretch'
.venv/bin/python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m stretch
```

| Mốc | Quan sát từ lần chạy xác minh |
|---|---|
| M1 | Manifest ghim snapshot `1001`. Đọc lại từ manifest lấy được 8 hash và phí COD **1.5%**. Snapshot hiện tại vẫn là `1002`, với phí **2.0%**. |
| M2 | Direct path đọc được 8 dòng và thao tác ghi phát sinh `PermissionError`. Ghi qua catalog đưa số dòng lên 9 và tạo snapshot mới. |
| M3 | Sau logical delete, latest ẩn chunk thu hồi, snapshot trước đó vẫn đọc được chunk và file còn trên đĩa. Sau expire, API đọc snapshot cũ phát sinh `KeyError` và file vẫn tồn tại. Orphan cleanup gỡ file thu hồi. |
| M4 | Ba lượt gọi embedder lần lượt là **8, 2 và 8**. Kết quả giữ **18** bản ghi, gồm 10 vector 64 chiều và 8 vector 128 chiều. |
| M5 | Có 4 file, quét 1 và bỏ qua 3. Hai chunk khớp là `CHUNK-COD-01A` và `CHUNK-COD-01B`. |
| S1 | Sau khi nâng lên định dạng v3, snapshot v2 đọc được 8 dòng và snapshot v3 đọc được 7 dòng. Các dòng ở snapshot v3 có `_row_id` và engine sinh sidecar JSON. |

Bằng chứng gồm [log core](../../lab/results/pytest-core.txt), [log edge và FROZEN](../../lab/results/pytest-edge.txt), [log stretch](../../lab/results/pytest-stretch.txt) và [manifest được sinh bởi M1](../../lab/results/run_manifest.json). Lần chạy lại M1 trên warehouse tạm cho manifest trùng từng byte với bản đã lưu.

### S1 — Căn cứ xét bonus +5

Snapshot v2 vẫn đọc được 8 dòng vì nó tham chiếu trạng thái trước thao tác xóa. Snapshot v3 đọc được 7 dòng vì sidecar JSON ghi vị trí hàng cần bỏ qua khi đọc. `_row_id` định danh các hàng trong kết quả v3. Hai test stretch đều đạt theo [log stretch](../../lab/results/pytest-stretch.txt). Rubric tính phần này riêng ngoài 100 điểm core.

## 4. Quyết định kỹ thuật

M4 dùng bộ ba `(chunk_hash, model_id, dimension)` làm khóa tái sử dụng. Khi hai chunk có nội dung giống nhau ở cùng cấu hình, lượt chạy dùng vector đã có cho nội dung đó. Đổi model hoặc dimension tạo khóa mới, nên các vector cũ vẫn tồn tại để phục vụ giai đoạn chuyển đổi. Chi phí lưu trữ tăng khi giữ nhiều cấu hình song song.

Engine của lab lưu metadata bằng JSON và dữ liệu bằng JSONL. Khóa writer và cập nhật con trỏ catalog chạy trên filesystem cục bộ. Bucket dùng MD5 và sidecar deletion vector dùng JSON mô phỏng Puffin. Embedder dùng hash để kiểm đếm số lần tính vector.

## 5. Khó khăn và cách xử lý

Shell ban đầu thiếu lệnh `python` và Python hệ thống thiếu pytest. Lần tạo môi trường đầu chọn Python 3.14 và bắt đầu biên dịch NumPy. Codex tạo lại `.venv` bằng Python 3.12, cài bản phân phối nhị phân của NumPy 2.0.2 và xác minh phiên bản trước khi chạy lại.

## 6. Tự đánh giá và sử dụng AI

Autograder đạt **8 test core** và **2 test stretch**. Bộ kiểm tra edge và FROZEN đạt **20 test**. Lượt chạy toàn bộ `lab/tests` đạt **35 test** và kiểm tra FROZEN xác nhận **17/17 file khóa**. Điểm chính thức và phần giải thích tại lớp do TA đánh giá theo rubric.

**Phạm vi hỗ trợ của AI.** Codex đọc tài liệu repo, thiết lập môi trường, triển khai M1–M5 và S1, chạy các lệnh kiểm thử, lưu đầu ra thực tế và soạn báo cáo này theo yêu cầu. Các số liệu có log đính kèm là kết quả từ lượt kiểm thử do Codex chạy. Tôi cũng đã tự chạy bài lab để kiểm chứng kết quả và tự giải thích cách làm.

## 7. Tài liệu tham khảo

- [Hướng dẫn học viên Lab 19](../../docs/student_guide.md)
- [Rubric Lab 19](../../docs/RUBRIC.md)
- [Phạm vi mô phỏng của engine](../../docs/references/README.md)
