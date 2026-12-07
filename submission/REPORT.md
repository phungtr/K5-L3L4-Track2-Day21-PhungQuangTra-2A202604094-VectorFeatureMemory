# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phùng Quang Trà · MSSV: 2A202604094 · Mã học viên (`--team`): 2A202604094

Máy đo: AMD Ryzen 7 8745H (8 lõi / 16 luồng), RAM khoảng 20 GB, Windows 11 Home + Docker Desktop, dùng `compose.yaml` (không dùng `compose.small.yaml`). Postgres và Qdrant mỗi bên được ghim 4 lõi.

Điều kiện đo:
- Đặt `PGHOSTADDR=127.0.0.1` để tránh lỗi IPv6. 5 dòng lỗi lúc 15:14–15:23 vẫn giữ trong `ramp.csv` nhưng bị loại khỏi phân tích.
- Đổi chế độ điện từ Balanced sang High performance lúc khoảng 16:00.
- Thêm `.venv` vào danh sách loại trừ của Defender lúc khoảng 16:37.

## Phần A: ngân sách SLO

**A1.** Ngân sách 100 ms (ước lượng):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng chiều đi: POS → acquirer → switch → issuer | 15 | nhiều chặng mạng |
| Xác thực thẻ, số dư, hạn mức ở core | 10 | truy vấn OLTP có index |
| Rule engine | 8 | luật trong bộ nhớ |
| Tra vector | ≤ 25 (p99) | bước đọc nặng nhất |
| Model chấm điểm | 12 | suy luận model nhỏ |
| Log và audit đồng bộ | 5 | commit trước khi trả lời |
| Mạng chiều về | 15 | như chiều đi |
| Dự phòng | 10 | đuôi trễ cộng dồn |
| **Tổng** | **100** | |

Vì sao SLO đặt trên p99: ở 2 000 TPS, 1% giao dịch chậm tương đương 20 giao dịch mỗi giây, tức khoảng 72 000 giao dịch mỗi giờ bị timeout hoặc bị từ chối. Trung bình che mất phần đuôi này.

**A2.** Exact search trên 70 119 dòng: p50 = 16,49 ms, p99 = 27,008 ms (`fraud.csv`, `index=none`). p99 đã vượt 25 ms nên cần ANN ngay ở quy mô này. Chi phí exact tăng tuyến tính theo số dòng, và p50 cũng vượt ngân sách từ khoảng 106 000 dòng. Từ đó ANN là bắt buộc.

**A3.** Ramp pg-hnsw `ef_search=40`, chế độ High performance (`ramp.csv`, `ramp.png`):

| conc | QPS | p99 (ms) | L = X·R | srvCPU (lõi) | R trung bình = L/X (ms) |
|---:|---:|---:|---:|---:|---:|
| 4 | 1 443,7 | 4,69 | 4,00 | 2,45 | 2,77 |
| 8 | 2 193,1 | 7,38 | 8,00 | 3,80 | 3,65 |
| 16 | 2 136,0 | 16,04 | 16,02 | 3,99 | 7,50 |
| 32 | 1 991,6 | 47,27 | 32,08 | 3,92 | 16,11 |
| 64 | 2 199,1 | 62,45 | 64,10 | 3,94 | 29,15 |

- Đầu gối nằm giữa conc 8 và 16. Từ đó QPS dừng ở khoảng 2 100–2 200, trong khi p99 tiếp tục tăng. srvCPU chạm khoảng 4 lõi, đúng bằng cpuset 0-3.
- L khớp với conc, sai lệch tối đa 0,25% (ở conc 32), nên số đo nhất quán. Sau đầu gối, tăng conc chỉ làm tăng thời gian xếp hàng.
- Số replica: chỉ dùng 70% công suất mỗi replica. Lý do: ở conc 4, hệ thống chạy 1 443,7 QPS (68% của 2 136) với p99 4,69 ms, còn sát đầu gối thì p99 lên 16,04 ms. Phần dư 30% dành cho đỉnh tải và tải ghi, vì ramp chỉ đo đọc. Tính ra 2 000 / (0,7 × 2 136) = 1,34, làm tròn thành **2 replica**. Thêm một replica dự phòng (N+1) thì cần **3**.

## Phần B: index và đánh đổi

**B1.** (`sweep.csv`, `state.json`, `pareto.png`)

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | không truyền; mặc định m=16, ef_construction=64 | 90,2 (Balanced); 66,9 và 60,3 (High perf) | 371,1 (index) | 881–1 010 | `ef_search=20` | 0,9016 | 2 465,6 (Balanced) |
| pg-vchordrq | không truyền; mặc định lists=300, build_threads=4 | 15,7 | 394,4 (index) | 878,5 | `probes=10` | 0,9092 | 1 624,9 (Balanced) |
| qd-int8 | không truyền; mặc định m=16, ef_construct=64, int8 quantile=0,99 | 10,1 (+ 11,5 nạp dữ liệu) | 1 033 (disk) | 555,1 | `ef=32` | 0,9059 | 2 711,4 (High perf) |

QPS của qd-int8 đo ở chế độ điện khác hai engine Postgres, nên không so trực tiếp được.

VectorChord build nhanh hơn HNSW khoảng 5,7 lần, đổi lại QPS thấp hơn 34% ở recall khoảng 0,90. `halfvec` chưa đo. Về lý thuyết, lưu float16 làm vector và index nhỏ đi khoảng một nửa, nên QPS có thể tăng vì đọc ít byte hơn và trúng cache nhiều hơn.

**B2.** pg-hnsw `ef_search=40`, lúc 16:06: QPS 2 298,0 / 2 492,6 / 2 486,6 (trung bình 2 425,7, dao động 8%); recall 0,9545 ở cả ba lần. Khác biệt tối thiểu đáng tin giữa hai cấu hình là khoảng **16% QPS**. Recall thì thay đổi giữa các lần build (xem B3), nên muốn so recall phải build lại.

**B3.** (`fraud.csv`; ô có hai số là lần build 1 / lần build 2)

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 27,008 |
| hnsw m=16 | `ef_search=5` | 0,4806 / 0,4883 | 0,5006 | 0,8880 / 0,8833 | 0,9677 / 0,9670 | 2,658 / 2,632 |
| hnsw m=16 | `ef_search=10` | 0,9469 / 0,9690 | 1,0000 | 0,8864 / 0,8860 | 0,9793 / 0,9780 | 2,632 / 2,525 |
| hnsw m=16 | `ef_search=20` | 0,9514 / 0,9716 | 1,0000 | 0,8864 / 0,8893 | 0,9796 / 0,9787 | 2,807 / 2,723 |
| hnsw m=16 | `ef_search=40` | 0,9567 / 0,9745 | 1,0000 | 0,8893 / 0,8904 | 0,9798 / 0,9791 | 2,934 / 2,844 |
| hnsw m=16 | `ef_search=100` | 0,9620 / 0,9790 | 1,0000 | 0,8897 / 0,8913 | 0,9799 / 0,9795 | 3,294 / 3,078 |
| hnsw m=4 | `ef_search=5` | 0,4560 / 0,4403 | 0,5006 / 0,5007 | 0,8860 / 0,8484 | 0,9646 / 0,9598 | 2,328 / 2,425 |
| hnsw m=4 | `ef_search=10` | 0,8566 / 0,7966 | 1,0000 | 0,8849 / 0,8628 | 0,9769 / 0,9727 | 2,708 / 2,708 |
| hnsw m=4 | `ef_search=20` | 0,8703 / 0,8106 | 1,0000 | 0,8869 / 0,8663 | 0,9780 / 0,9740 | 2,644 / 2,499 |
| hnsw m=4 | `ef_search=40` | 0,8803 / 0,8214 | 1,0000 | 0,8891 / 0,8719 | 0,9780 / 0,9755 | 2,553 / 2,563 |
| ivfflat lists=265 | `probes=1` | 0,8818 | 0,9997 | 0,8867 | 0,9779 | 2,470 |
| ivfflat lists=265 | `probes=2` | 0,9791 | 1,0000 | 0,8902 | 0,9796 | 3,096 |
| ivfflat lists=265 | `probes=4` | 0,9986 | 1,0000 | 0,8913 | 0,9796 | 3,469 |
| ivfflat lists=265 | `probes=8` | 0,9999 | 1,0000 | 0,8915 | 0,9796 | 4,939 |
| ivfflat lists=265 | `probes=32` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 11,660 |

- **B3a.** Hai cấu hình có fill < 1 là HNSW `ef_search=5` (khoảng 0,50) và IVFFlat `probes=1` (0,9997). Cơ chế chung: index chỉ sinh ra một tập ứng viên có giới hạn, nên `LIMIT k` không lấy đủ k dòng. Với HNSW, tập này có tối đa `ef_search` phần tử. Với IVFFlat, ứng viên chỉ đến từ các list được probe, và có list chứa ít hơn k dòng. Cả hai trường hợp đều không báo exception. Ở production, phát hiện bằng metric fill = số dòng trả về / k và cảnh báo khi fill < 1.
- **B3b.** Ở `ef_search=5`, recall giảm khoảng 0,51 nhưng catch chỉ giảm 0,004–0,008. Lý do: 97,55% giao dịch gian lận là rút cạn tài khoản (`drained_share_fraud` = 0,9755, lấy từ output `bank-prepare` trên terminal, không lưu thành tệp), nên chúng dồn thành một cụm. Láng giềng của một giao dịch gian lận gần như đều là gian lận, nên thiếu một nửa top-k vẫn không đổi nhãn đa số. Với m=4, đồ thị kết nối kém nên tìm kiếm dễ lạc khỏi cụm: catch giảm tới 0,043, và hai lần build lệch nhau 0,059 recall dù đã tăng `ef_search`.
- **B3c.** Ở quy mô 100 triệu giao dịch (gấp khoảng 1 426 lần), exact sẽ có p99 khoảng 38,5 s. Trong khi đó IVFFlat `probes=4` đạt catch 0,8913 với p99 3,469 ms. Ở quy mô lớn, ANN là lựa chọn duy nhất.
- **B3d.** Tỉ lệ gian lận theo tuần: 0,00225 → 0,00149 → 0,00335 → 0,01881 → 0,02815 (`data/paysim/paysim-stats.json`). Tuần 4–5 có tỉ lệ gian lận cao gấp 8–12 lần tuần 1. Nếu bộ nhớ chỉ giữ hồ sơ gian lận cũ, phần lớn ca gian lận mới sẽ không có láng giềng gian lận nào, nên catch giảm dần khi bộ nhớ già đi. Đây là dự đoán, chưa đo catch theo tuần. Vì vậy cần luật độ tươi: hồ sơ mới phải tra được trong vòng ≤ 2 s.

## Phần C: lọc theo chi nhánh và RLS

(`branch.csv`, 180 000 dòng, k = 10, `ef_search=40`)

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,390 | 0,3743 | 2,755 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,000 | 0,9257 | 5,380 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,000 | 0,9300 | 4,433 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,000 | 1,0000 | 21,368 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,390 | 0,3743 | 7,844 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,000 | 0,9257 | 17,759 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,000 | 0,9933 | 9,462 | 0 | filtered HNSW, 17 605 điểm |
| 18 (1,04%) | post-filter | 0,047 | 0,0460 | 3,080 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,000 | 0,9120 | 19,778 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,000 | 0,9470 | 13,288 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,000 | 1,0000 | 10,079 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,047 | 0,0460 | 9,390 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,000 | 0,9120 | 32,134 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,000 | 1,0000 | 7,684 | 0 | payload-index scan (exact), 1 864 điểm |
| 95 (0,20%) | post-filter | 1,000 | 1,0000 | 2,481 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-strict | 1,000 | 1,0000 | 5,014 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-relaxed | 1,000 | 1,0000 | 3,683 | 0 | btree bitmap + sort |
| 95 (0,20%) | exact-btree | 1,000 | 1,0000 | 2,642 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls | 1,000 | 1,0000 | 10,476 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls-iterative | 1,000 | 1,0000 | 11,460 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,000 | 1,0000 | 6,123 | 0 | payload-index scan (exact), 358 điểm |

- **C1.** Fill kỳ vọng tính bằng 40 × tỉ lệ / k:
  - Chi nhánh 1: kỳ vọng 0,391, đo được 0,390.
  - Chi nhánh 18: kỳ vọng 0,042, đo được 0,047.
  - Chi nhánh 95: kỳ vọng 0,008 nhưng đo được 1,000, vì planner chọn btree + sort, tức là quét exact.

  Ở chi nhánh 1%, giao dịch viên chỉ thấy trung bình 0,47 dòng trên 10. Phần lớn lần tra ra danh sách trống, trông như "không có giao dịch tương tự". Cả 21 dòng trong bảng đều có 0 dòng lạ, kể cả dòng có recall 0,046. Vì vậy kiểm "0 dòng lạ" là chưa đủ, phải đo thêm fill và recall.
- **C2.** Chi nhánh 0,2% đi btree bitmap + sort, p99 2,642 ms. Ở chi nhánh 10%, exact-btree mất 21,368 ms (85% ngân sách), trong khi iterative-relaxed chỉ mất 4,433 ms. Ở chi nhánh 1%, exact-btree thắng: 10,079 ms và recall 1. Luật chọn đường: **chi nhánh dưới khoảng 5 000 dòng đi exact-btree, lớn hơn thì đi HNSW iterative-relaxed.** Ngưỡng 5 000 được nội suy từ hai điểm đo, cần đo thêm để xác nhận.
- **C3.** Relaxed tốt hơn strict ở cả recall lẫn p99: chi nhánh 1 là 0,930 so với 0,926 và 4,4 so với 5,4 ms; chi nhánh 18 là 0,947 so với 0,912 và 13,3 so với 19,8 ms. Đổi lại, relaxed trả kết quả không đúng thứ tự khoảng cách. Nếu quên sắp xếp lại ở truy vấn bên ngoài, dòng đầu trên màn hình có thể không phải láng giềng gần nhất, và mọi xử lý dựa vào thứ hạng (lấy top-1, chấm điểm theo vị trí) sẽ sai mà không báo lỗi. Ngoài ra, RLS làm đường iterative đắt hơn hẳn: rls-iterative ở chi nhánh 18 mất **32,134 ms, vượt SLO**.
- **C4.** (`leak-20261207-155329.json`, 8/8 pass)

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | đường chuẩn |
| analyst quên đặt branch | 0 | 0 | fail-closed |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | rò ngữ cảnh qua connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | rò toàn ngân hàng |
| view `security_invoker=true` | 1 864 | 0 | đã sửa |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | rò kín, trông như kết quả bình thường |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | không rò nhưng fill thấp như C1 |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | đúng thiết kế, bắt buộc audit |

  Cách sửa và kiểm thử CI cho từng đường rò:
  - **Pool:** dùng `SET LOCAL` và chạy `DISCARD ALL` khi trả connection về pool. CI: request sau không đặt branch phải thấy 0 dòng.
  - **View:** đặt `security_invoker = true`. CI: kiểm `foreign_rows = 0` và quét catalog tìm view nào thiếu cờ này.
  - **SECURITY DEFINER:** mặc định dùng INVOKER. CI: fail nếu có hàm `prosecdef = true` chạm vào bảng giao dịch.
  - **BYPASSRLS:** role ứng dụng không phải owner, không có `BYPASSRLS`, và bảng bật `FORCE ROW LEVEL SECURITY`. CI: kiểm `rolbypassrls`, `rolsuper` và `relforcerowsecurity`.
- **C5.** Qdrant không có RLS, nên filter `branch_id` phải do một gateway hoặc repository duy nhất tự chèn vào mọi request, kèm kiểm thử CI. Cái giá phải trả:
  - Cần thêm payload index.
  - Mọi truy vấn đều tốn chi phí lọc (9,462 ms ở chi nhánh 10%).
  - Chi nhánh dưới `full_scan_threshold` (khoảng 2 560) bị quét exact.
  - Việc cô lập nằm ở code ứng dụng, không tự fail-closed như RLS.

## Phần D: cuộc đua giờ cao điểm

`results/leaderboard.csv` (2026-12-07 16:44:55), `results/race-2A202604094-qd-int8-20261207-164455.json`: qd-int8, `ef=64`, QPS 3 890,3, p99 8,13 ms, recall 0,9513, 0 ghost, 0 lỗi.

`insert_lag_p99_s`: 0,096 · `erasure_lag_p99_s`: 0,073 · `write_ratio`: 0,996

Chuẩn bị: lượt churn 16:29 có 16 lỗi do Defender quét `.venv` và client khởi động muộn. Sau khi thêm loại trừ Defender, lượt churn 16:37 (cũng là lượt làm nóng máy) có 0 lỗi. `stats_before.status` của lượt race đã là `green`.

1. pg-hnsw đã kịch trần CPU: đầu gối ở khoảng 2 136–2 193 QPS khi dùng 3,99/4 lõi (A3). Trên cùng 4 lõi, qd-int8 đạt 3 890,3 QPS, cao hơn 67%.
2. Mức chênh 67% vượt xa ngưỡng nhiễu 16% ở B2. Ngược lại, race so với churn 16:37 (3 650,0) chỉ chênh 6,6%, nằm trong nhiễu.
3. Chọn `ef=64` chứ không phải `ef=32`, vì `ef=32` chỉ dư 0,006 recall (B1). Với `ef=64`, race dư 0,051 recall và 16,9 ms p99.
4. B3d cho thấy tỉ lệ gian lận tuần 5 gấp 12,5 lần tuần 1, nên mẫu mới phải tra được ngay. Race đạt insert lag 0,096 s và erasure lag 0,073 s với 0 ghost, còn rất xa ngưỡng 2 s.
5. p99 tăng dần trong lượt chạy vì điểm mới chưa kịp được index. Cuối race, `stats_after` ghi `live_rows` 97 339 nhưng `indexed` chỉ 95 040, tức khoảng 2 300 điểm nằm ngoài HNSW và phải quét exact ở mỗi truy vấn. Phần C cho thấy Qdrant cũng dùng phép quét exact khi tập điểm nhỏ (1 864 và 358 điểm, dưới `full_scan_threshold` khoảng 2 560). Không so trực tiếp thời gian giữa hai trường hợp, vì Phần C dùng dữ liệu chi nhánh ít chiều với 1 client, còn race dùng Cohere 768 chiều với 16 client.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector trong Postgres sẵn có**, cấu hình pg-hnsw m=16, `ef_search=40`; chi nhánh nhỏ đi exact-btree theo luật ở C2. Phương án này dùng lại được backup, audit và RLS có sẵn. Race chạy bằng Qdrant vì race chỉ chấm QPS trên một máy. pgvector vẫn đạt SLO với 2–3 replica và không phải thêm hệ thống mới.

1. **Số đo** (`ef_search=40`):
   - Lượt churn 16:26 (16 client, có ghi đồng thời): p99 12,79 ms, recall 0,9555, insert lag 0,546 s, 0 ghost, 0 lỗi.
   - Ramp chỉ đọc: p99 16,04 ms, 2 136,0 QPS.
   - catch@1%: 0,8893 / 0,8904 (exact: 0,8915).
   - Chi nhánh 1% đi exact-btree: fill 1,000, p99 10,079 ms.
2. **Cô lập chi nhánh:** dùng RLS + `FORCE` + `SET LOCAL`, có tính fail-closed (NĐ 356, Điều 4 khoản 2; Luật 91, Điều 30). Bốn đường rò ở C4 đều có kiểm thử CI. Nếu rò ra production thì đó là sự cố, phải báo trong 72 giờ (NĐ 356, Điều 8; Luật 91, Điều 23 khoản 1). Chưa đo: đường exact-btree khi bật RLS.
3. **Dữ liệu nhạy cảm và quyền xoá:**
   - Lịch sử giao dịch tại tổ chức tín dụng là dữ liệu nhạy cảm (NĐ 356, Điều 4 khoản 1 điểm k).
   - Embedding vẫn là dữ liệu cá nhân vì chưa được khử nhận dạng (Luật 91, Điều 2 khoản 1): vector gắn với `customer_id`, và phép tra láng giềng trả lại giao dịch của chính khách đó.
   - Cơ chế xoá (Luật 91, Điều 4 khoản 1 điểm d; Điều 14 khoản 1): `DELETE` theo `customer_id`, 0 ghost, erasure lag 0,469 s.
   - Biện pháp an toàn (Điều 14 khoản 3): chạy VACUUM sau mỗi đợt xoá (với Qdrant là chờ optimizer). Backup được mã hoá và đi kèm danh sách xoá.
   - Thời hạn 2 ngày làm việc để phản hồi và 20 ngày để thực hiện (NĐ 356, Điều 5 khoản 4). Nút thắt nằm ở quy trình và backup, không phải ở 0,469 s.
   - Ngoại lệ (Điều 14 khoản 2 → Điều 19 khoản 1 điểm b): giao dịch thuộc vụ gian lận đang điều tra được giữ lại. Khi đó vector chuyển sang bảng cách ly mà chỉ role điều tra đọc được, và phải thông báo cho chủ thể (Điều 14 khoản 5).
4. **TT 09/2020** (chưa kiểm tra các văn bản sửa đổi sau 2020):
   - **Cấp độ 4.** Hệ thống chạy 24/7 nên ít nhất cấp độ 3 (Điều 5 khoản 4 điểm c). Với giả định ngân hàng có từ 10 triệu khách trở lên, hệ thống lên cấp độ 4 (khoản 5 điểm b). Bộ nhớ tra cứu là một thành phần nên lấy cấp cao nhất của hệ thống (khoản 7).
   - **Thông tin cá nhân** (Điều 4 khoản 3, vì khoản này bao gồm thông tin về giao dịch), không phải thông tin bí mật (khoản 4). Điều 8 khoản 3 không bắt buộc mã hoá với loại này, nhưng vẫn mã hoá volume và backup theo NĐ 356, Điều 4 khoản 2. Có phương án chống thất thoát dữ liệu (Điều 8 khoản 4).
   - **Sao lưu** (Điều 22): sao lưu tự động trong 24 giờ, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục hằng năm. Sau mỗi lần khôi phục phải áp lại danh sách xoá.
   - **Log** (Điều 26): lưu 3 tháng trực tuyến tập trung và 1 năm ở bản sao lưu, ghi cả truy vấn qua `etl_job` và qua các hàm `SECURITY DEFINER`. Quản trị viên không được xoá hay sửa log của chính mình.
   - **Tài khoản** (Điều 28 khoản 1 điểm c, d; Điều 30 khoản 3): `etl_job` có `BYPASSRLS` nên phải gán cho một người chịu trách nhiệm và chỉ dùng cho ETL. Superuser chỉ truy cập qua máy trung gian, có giới hạn thời gian. Mọi hàm `SECURITY DEFINER` phải được duyệt.
   - **Nếu thêm Qdrant:** đây là hệ thống thứ hai, cũng cấp độ 4, nên phải làm lại toàn bộ phần sao lưu, log, tài khoản và mã hoá. Dữ liệu phải xoá ở hai nơi và có đối soát giữa hai nơi.
5. **Rollback** (Điều 41): giữ index cũ chạy song song để chuyển lại bằng cấu hình trong vài giây. Build lại index mất 60–90 s. Có thể tắt tính năng bằng feature flag. Khâu chậm nhất là phát hiện catch giảm, vì nhãn gian lận về muộn.
6. **Giới hạn của bằng chứng:**
   - PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy cho độ khó.
   - Closed loop đánh giá thấp đuôi độ trễ.
   - 100K vector nằm gọn trong RAM.
   - Đo trên Windows + Docker Desktop, load generator tranh CPU, chế độ điện đổi giữa buổi.

## Ghi chú dùng AI

- **Công cụ:** Claude Code.
- **Dùng vào việc gì:** cài đặt, chạy đo, gỡ lỗi IPv6 và Qdrant, trích số liệu từ `results/` và `docs/`, giải thích khái niệm, rà soát báo cáo và đối chiếu các dẫn chiếu pháp lý với `docs/LEGAL_NOTES.md`.
- **Phần tự kiểm lại bằng số đo:**
  - Đối chiếu từng số trong các bảng với `results/` (`ramp.csv`, `sweep.csv`, `fraud.csv`, `branch.csv`, `leak-*.json`, `race-*.json`).
  - Tính lại L = X·R, độ dao động ở B2, fill kỳ vọng ở C1 và số replica.
  - Kiểm lại lựa chọn qd-int8 bằng hai lượt churn (16:29 và 16:37) trước khi đua.
  - Ghi rõ nguồn cho hai số không nằm trong `results/`: `drained_share_fraud` và tỉ lệ gian lận theo tuần.