# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đặng Đức Cương · MSSV: 2A202603680 · Mã học viên (`--team`): hv2A202603680

Máy đo: CPU AMD Ryzen 5 5600H, 6 lõi vật lý (12 luồng), RAM 15,4 GB, Windows 11 Pro, `compose.yaml`. Trên máy này phải đặt `PGHOSTADDR=127.0.0.1` vì `localhost` thử IPv6 trước làm client vào trễ cửa sổ đo; không tệp frozen nào bị sửa.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms (ước lượng thiết kế, không phải số đo):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Cổng API, giải mã, xác thực | 8 | Kiểm token, chữ ký, quyền chi nhánh |
| Nạp hồ sơ thẻ, số dư, hạn mức | 15 | Truy vấn điểm trên CSDL lõi |
| Tạo đặc trưng và vector giao dịch | 10 | Tổng hợp lịch sử gần nhất |
| Tra vector | ≤ 25 (p99) | Một lượt gọi mạng cộng tìm top-k và chấm điểm theo nhãn hàng xóm |
| Mô hình rủi ro và luật nghiệp vụ | 17 | Kết hợp điểm vector với luật velocity, geo |
| Ghi kết quả, phản hồi | 10 | Lưu trạng thái, trả về POS |
| Dự phòng | 15 | Đuôi độ trễ của các bước, mạng, thử lại |

Tổng 100 ms. Tra vector nhận một phần tư ngân sách vì đây là bước thêm mới: nó không được lấy mất thời gian của các bước bắt buộc, và vẫn phải chừa dự phòng cho đuôi độ trễ.

Vì sao SLO đặt trên p99 chứ không phải trung bình: trung bình che mất phần đuôi (ví dụ giả định 99 yêu cầu 5 ms và 1 yêu cầu 500 ms vẫn cho trung bình khoảng 10 ms). Ở 2 000 TPS, 1% chậm nhất là 20 giao dịch mỗi giây. Giao dịch vượt ngân sách phải chuyển sang giám sát bất đồng bộ, gian lận có thể lọt qua trước khi bị phát hiện.

**A2.** Exact search trên PaySim, 70 119 dòng, 10 chiều, 1 client: p50 = 10,09 ms, p99 = 11,26 ms (`results/fraud.csv`, `index=none`).

Ở quy mô này chưa cần ANN vì p99 nằm trong 25 ms. Exact tính khoảng cách tới mọi dòng nên thời gian tăng gần tuyến tính: p99 chạm 25 ms ở khoảng 70 119 × 25 / 11,26 ≈ 155 700 dòng. Đây là ước lượng lạc quan vì mới đo 1 client; khi nhiều client tranh CPU thì ngưỡng thấp hơn. Vậy từ khoảng 150 000 dòng, hoặc sớm hơn ở giờ cao điểm, cần ANN.

**A3.** Đầu gối (`results/ramp.csv`, `pg-hnsw`, `ef_search=40`, lượt 17:04):

| conc | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---:|---:|---:|---:|---:|---:|---:|
| QPS | 320,0 | 827,6 | 1 601,2 | 2 048,5 | 1 900,0 | 1 923,6 | 1 611,6 |
| p99 (ms) | 11,96 | 4,75 | 4,46 | 9,58 | 25,24 | 55,72 | 136,60 |
| lõi server | 0,64 | 1,22 | 2,41 | 3,77 | 3,94 | 3,96 | 3,88 |
| L=X·R | 1,00 | 2,00 | 4,00 | 8,01 | 16,00 | 32,03 | 64,14 |

Đầu gối ở `conc=8`: từ 4 lên 8, QPS chỉ tăng 28%; từ 8 lên 16 QPS giảm trong khi p99 từ 9,58 lên 25,24 ms. Nguyên nhân là Postgres đã dùng 3,77–3,94 trên 4 lõi được ghim, nên client thêm vào chỉ xếp hàng. Lượt 16:39 cũng đạt đỉnh ở `conc=8` (2 384,4 QPS, p99 7,83 ms).

Little: L = X·R khớp `conc` ở mọi mức, cho thấy phép đo closed loop nhất quán.

Số replica cho 2 000 TPS: lấy lượt thấp hơn tại đầu gối, 2 048,5 QPS (p99 9,58 ms), chỉ dùng 80% công suất, tức 1 638,8 QPS mỗi bản. ⌈2 000 / 1 638,8⌉ = 2, cộng 1 bản dự phòng (N+1) thành **3 replica**. Mất một bản thì mỗi bản còn lại chịu 1 000 QPS. Một "replica" ở đây là Postgres 4 lõi, 3 GB; con số chưa tính luồng ghi/xoá và chỉ đúng ở cỡ 95 000 vector.

Ghi chú dữ liệu: các dòng 16:33 (lỗi kết nối), 16:54 `conc=32` (máy đứng, L = 2 691) và 17:03 (lượt bị ngắt) trong `ramp.csv` không được dùng. Dòng `nan` lúc 16:33 cũng làm trục p99 của `results/ramp.png` sai, nên p99 lấy từ CSV.

## Phần B: index và đánh đổi

**B1.** `results/sweep.csv`, 8 client, `--opt` mặc định, kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 58,6 | 371,1 | 892,2 | `ef_search=20` | 0,9040 | 2 807,6 |
| pg-vchordrq | mặc định | 17,0 | 394,4 | 889,6 | `probes=10` | 0,9030 | 1 956,4 |
| qd-int8 | mặc định | 19,3 | 755,0 | 508,2 | `ef=32` | 0,9049 | 2 737,8 |

VectorChord build nhanh hơn HNSW 3,45 lần (17,0 so với 58,6 s) vì IVF chỉ chia vector vào các cụm, còn HNSW phải chèn từng vector, tìm hàng xóm và nối cạnh. Cái giá là QPS: ở recall ≈ 0,90 thấp hơn khoảng 30% (1 956,4 so với 2 807,6), ở recall ≈ 0,95 là 1 453,6 so với 2 029,4.

`halfvec`: không đo. Theo cơ chế, nó lưu mỗi chiều 2 byte thay vì 4 byte nên phần vector nhỏ đi một nửa (phần cạnh đồ thị không đổi), đọc ít dữ liệu hơn mỗi lần so khoảng cách, nên QPS có thể tăng.

**B2.** `qd-int8`, `ef=64`, bốn lượt (`results/sweep.csv`): QPS 2 508,1 / 2 530,9 / 2 547,8 / 2 541,8 (biên độ 1,6%); recall 0,9501 cả bốn lượt; p99 6,16 / 5,76 / 5,86 / 5,54 ms.

1,6% chỉ là dao động khi chạy liên tiếp. Giữa hai thời điểm khác nhau, cùng cấu hình `pg-hnsw` ở `conc=8` cho 2 048,5 và 2 384,4 QPS, lệch khoảng 16% (`results/ramp.csv`). Vì vậy chỉ tin chênh lệch QPS giữa hai cấu hình khi nó lớn hơn khoảng 20% và lặp lại qua nhiều lượt. Recall ổn định hơn nhiều.

**B3.** PaySim, k=10 (`results/fraud.csv`, lượt chạy đầu của mỗi cấu hình):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact | không index | 1,000 | 1,00 | 0,8915 | 0,9796 | 11,26 |
| hnsw | m=16, ef_search=5 | 0,481 | 0,50 | 0,896 | 0,9688 | 1,27 |
| hnsw | m=16, ef_search=10 | 0,955 | 1,00 | 0,890 | 0,9793 | 1,23 |
| hnsw | m=16, ef_search=40 | 0,963 | 1,00 | 0,892 | 0,9795 | 1,27 |
| hnsw | m=4, ef_search=5 | 0,406 | 0,50 | 0,829 | 0,9528 | 1,15 |
| hnsw | m=4, ef_search=10 | 0,745 | 1,00 | 0,864 | 0,9714 | 1,12 |
| hnsw | m=4, ef_search=40 | 0,779 | 1,00 | 0,881 | 0,9758 | 1,21 |
| ivfflat | lists=265, probes=1 | 0,876 | 1,00 | 0,890 | 0,9774 | 1,13 |
| ivfflat | lists=265, probes=4 | 0,998 | 1,00 | 0,891 | 0,9796 | 1,70 |
| ivfflat | lists=265, probes=32 | 1,000 | 1,00 | 0,892 | 0,9796 | 6,15 |

- **B3a.** `ef_search=5` (cả m=16 và m=4) cho `fill` = 0,50: HNSW chỉ giữ tối đa 5 ứng viên nên không thể trả 10 dòng. Không có exception. Trong production cần đo số dòng trả về trên k và tỉ lệ truy vấn thiếu k.
- **B3b.** (i) m=16, `ef_search=5`: recall còn 0,481 / 0,490 / 0,488 qua ba lần build, catch@1% 0,896 / 0,883 / 0,890, gần mức exact 0,8915. (ii) m=4, `ef_search=10`: recall cao hơn nhiều (0,745 / 0,854 / 0,803) nhưng catch lại thấp hơn (0,864 / 0,853 / 0,861); ở `ef_search=40` là 0,881 / 0,870 / 0,873. Hai cách làm recall giảm không làm catch giảm như nhau. Ở (i), recall ≈ 0,49 với fill 0,50 nghĩa là 5 dòng trả về hầu hết là hàng xóm đúng và gần nhất, mà điểm số có trọng số theo khoảng cách nên các dòng này quyết định. Ở (ii), đồ thị thưa trả đủ 10 dòng nhưng bỏ lỡ cả một số hàng xóm gần, thay bằng điểm xa hơn. AUC ở (i) vẫn giảm (0,9688 so với 0,9795), nên fill thiếu không vô hại. Đề xuất cho hội đồng: đặt SLO trên **cả hai**: recall và fill là chốt kỹ thuật đo được ngay; catch@FPR là chỉ số nghiệp vụ, đo khi đã có nhãn.
- **B3c.** HNSW m=16 `ef_search=40` có p99 1,27 ms, nhanh hơn exact (11,26 ms) khoảng 8,9 lần, catch gần như giữ nguyên. Ở 100 triệu giao dịch (gấp khoảng 1 426 lần), nếu exact tăng tuyến tính thì p99 khoảng 16 giây. ANN chỉ duyệt một phần nhỏ dữ liệu, số bước tăng chậm hơn nhiều so với số dòng; nhưng ở quy mô đó RAM cho index là ràng buộc mới và chưa được đo.
- **B3d.** Tỉ lệ gian lận PaySim đổi mạnh theo thời gian. Khi kiểu gian lận mới chưa có trong bộ nhớ, index vẫn tìm đúng hàng xóm gần nhất (recall không giảm) nhưng các hàng xóm đó không mang nhãn gian lận, nên catch giảm. Vì vậy yêu cầu ca gian lận mới xác nhận phải tra được trong 2 s là cần thiết.

## Phần C: lọc theo chi nhánh và RLS

`results/branch.csv`, k=10, `ef_search=40`, 300 truy vấn, 1 client. Mỗi ô: fill / recall / p99 (ms). Mọi dòng có `foreign_rows` = 0.

| chế độ | CN 1 (9,78%) | CN 18 (1,04%) | CN 95 (0,20%) |
|---|---|---|---|
| post-filter | 0,39 / 0,367 / 1,67 | 0,05 / 0,043 / 1,98 | 1,00 / 1,000 / 1,27 |
| iterative-strict | 1,00 / 0,913 / 1,53 | 1,00 / 0,908 / 9,28 | 1,00 / 1,000 / 1,23 |
| iterative-relaxed | 1,00 / 0,922 / 1,63 | 1,00 / 0,940 / 5,93 | 1,00 / 1,000 / 1,16 |
| exact-btree | 1,00 / 1,000 / 9,53 | 1,00 / 1,000 / 2,63 | 1,00 / 1,000 / 1,21 |
| rls | 0,39 / 0,367 / 4,28 | 0,05 / 0,043 / 4,20 | 1,00 / 1,000 / 4,59 |
| rls-iterative | 1,00 / 0,913 / 4,58 | 1,00 / 0,908 / 12,80 | 1,00 / 1,000 / 5,51 |
| qdrant | 1,00 / 1,000 / 6,71 | 1,00 / 1,000 / 3,96 | 1,00 / 1,000 / 2,80 |

`plan`: CN 1 và CN 18 dùng HNSW index scan (exact-btree dùng btree bitmap + sort); CN 95 dùng btree bitmap + sort ở mọi chế độ Postgres. Qdrant: filtered HNSW ở CN 1, quét payload index (exact) ở CN 18 và CN 95.

- **C1.** Fill kỳ vọng = 40 × tỉ lệ chi nhánh / 10: CN 1 là 0,391 (đo 0,39); CN 18 là 0,041 (đo 0,046). Giao dịch viên ở chi nhánh 1% trung bình thấy chưa tới 1 dòng trên 10, nhiều lần tra không thấy gì, và không có thông báo lỗi. Kiểm thử "0 dòng lạ" chưa đủ vì hệ thống trả thiếu hoặc trả rỗng vẫn đạt. Cần thêm: khi chi nhánh có đủ dữ liệu thì fill = 1,00 và recall ≥ 0,90.
- **C2.** Ở CN 95 (358 dòng) planner bỏ HNSW, dùng btree theo `branch_id` rồi tính khoảng cách chính xác, nên recall 1,000, p99 1,27 ms. Ở CN 1, exact-btree tốn p99 9,53 ms, gấp 6,2 lần iterative-strict (1,53 ms). Ở CN 18 planner vẫn chọn HNSW dù exact-btree nhanh hơn (2,63 so với 5,93–9,28 ms). Luật đề xuất theo số dòng: chi nhánh tới khoảng 2 000 dòng dùng btree + exact; cỡ 17 000 dòng trở lên dùng HNSW iterative. Khoảng giữa chưa đo.
- **C3.** Ở CN 18, relaxed có p99 5,93 ms, recall 0,940; strict 9,28 ms, 0,908. Relaxed bỏ yêu cầu giữ đúng thứ tự trong lúc quét để đổi lấy quét hiệu quả hơn. Chênh p99 dưới 2× và mới đo một lượt, nên mức nhanh hơn chưa chắc chắn. Vì thứ tự có thể lệch, phải sắp xếp lại bên ngoài bằng CTE `MATERIALIZED`; nếu quên, top-k trả về sai thứ tự và điểm tính theo hạng hàng xóm có thể sai.
- **C4.** `results/leak-20261207-173557.json`:

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1 864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed |
| pool: request trước SET (session), request sau quên | 17 605 | 17 605 | rò: ngữ cảnh còn trên connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | rò: view chạy bằng quyền owner |
| view `security_invoker=true` | 1 864 | 0 | đã sửa |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | rò: hàm chạy bằng quyền owner |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | đã sửa (nhưng chỉ còn 2 dòng: vấn đề lọc sau index) |
| role BYPASSRLS (etl_job) | 180 000 | 178 136 | đúng cho ETL, phải audit |

Cách sửa và kiểm thử CI cho bốn đường lách:

1. **Pool:** chỉ dùng `SET LOCAL app.branch_id` (hoặc `set_config(..., true)`) trong transaction; pooler reset khi trả kết nối. *CI:* trên cùng một connection, request 1 đặt chi nhánh 1 rồi kết thúc, request 2 không đặt gì phải thấy 0 dòng.
2. **View:** tạo với `WITH (security_invoker = true)`. *CI:* quét `pg_class.reloptions` mọi view trên bảng có RLS, và truy vấn bằng role `analyst` phải có 0 dòng lạ.
3. **SECURITY DEFINER:** chuyển sang `SECURITY INVOKER`. *CI:* `pg_proc.prosecdef` phải là false cho các hàm tra cứu; gọi bằng `analyst` có 0 dòng lạ.
4. **BYPASSRLS:** role phục vụ API không có `BYPASSRLS` hay superuser; `etl_job` tách riêng, có audit. *CI:* `pg_roles.rolsuper` và `rolbypassrls` của role ứng dụng đều false.

- **C5.** Qdrant tính exact ở CN 18 (1 864 điểm) và CN 95 (358 điểm) vì số điểm khớp dưới `full_scan_threshold` ≈ 2 560; CN 1 (17 605 điểm) đi filtered HNSW, là tìm xấp xỉ (lượt này vẫn đạt recall 1,000). Đây cùng ý với luật ở C2: tập sau lọc nhỏ thì quét hết, lớn thì dùng đồ thị. Qdrant không có RLS, nên đặt một gateway bắt buộc: lấy `branch_id` từ JWT, tự chèn filter vào mọi request, và chặn truy cập thẳng vào cổng Qdrant (kèm API key). Giá phải trả: thêm một chặng mạng, thêm một thành phần phải vận hành, và lỗi ở gateway có thể làm rò toàn bộ.

## Phần D: cuộc đua giờ cao điểm

Lượt đua (`results/leaderboard.csv`, `results/race-hv2A202603680-qd-int8-20261207-223212.json`): `qd-int8`, `ef=64`, 16 client, 60 s. QPS 2 132,9; p99 16,71 ms; recall 0,9482; 0 ghost; 0 lỗi; đạt cả 6 điều kiện (1/3 lượt).

`insert_lag_p99_s`: 0,31 (max 2,6) · `erasure_lag_p99_s`: 0,276 (max 2,574) · `write_ratio`: 0,963 (2 890/3 000 dòng, 231/240 khách).

Năm câu giải thích:

1. **p99:** ở 8 client `qd-int8 ef=64` có p99 6,16 ms (`sweep.csv`), còn xa 25 ms; ở 16 client kèm ghi/xoá là 16,71 ms. `pg-vchordrq probes=20` từ 13,13 ms ở 8 client lên 29,34 ms khi dượt 16 client (`results/churn-pg-vchordrq-20261207-174152.json`), trượt SLO.
2. **Recall:** `ef=32` chỉ đạt 0,9049 khi sweep và 0,9078 khi dượt (`results/churn-qd-int8-20261207-174406.json`), quá sát 0,90. `ef=64` đạt 0,9501, đổi lại QPS giảm khoảng 8% (2 737,8 xuống 2 508,1), nhỏ hơn ngưỡng nhiễu ở B2.
3. **Đầu gối:** đua ở 16 client, tức đã qua đầu gối đo ở A3 (trên `pg-hnsw`). Qdrant dùng 3,54/4 lõi trong lượt đua nên còn ít dư địa; 2 132,9 QPS là thông lượng khi chạy hết tải, không phải công suất an toàn của một bản.
4. **Chi nhánh:** Qdrant giữ fill 1,00 và recall 1,000 ở cả ba chi nhánh (`branch.csv`) mà không cần chỉnh SQL; Postgres cũng đạt được nhưng phải dùng iterative scan hoặc exact-btree. Lượt đua không đo lọc chi nhánh.
5. **Rủi ro còn lại:** `write_ratio` 0,963 chỉ hơn ngưỡng 1,3 điểm phần trăm, trong khi các lượt dượt ghi được 2 995/3 000; `insert_lag` max 2,6 s. Một lượt chạy lại trên máy khác có thể kém hơn.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn: kết hợp.** Postgres là hệ thống nguồn (hồ sơ, lineage `customer_id`, RLS); Qdrant (`qd-int8`, `ef=64`) phục vụ tra vector. Đường đồng bộ Postgres → Qdrant **chưa được xây và chưa được đo**; lab ghi và xoá thẳng vào Qdrant. Đây là điều kiện phải kiểm trước khi triển khai.

1. **Số đo.** Dưới tải 16 client có ghi/xoá: p99 16,71 ms, 2 132,9 QPS, recall 0,9482, insert lag p99 0,31 s (`race-…json`). Rẻ nhất đạt recall ≥ 0,90 ở 8 client: `ef=32`, 2 737,8 QPS (`sweep.csv`). Fill ở chi nhánh 1%: 1,00 (`branch.csv`). catch@1% ≈ 0,89 đo trên PaySim bằng pgvector ở recall 0,955–1,000 (`fraud.csv`), **chưa đo trên cấu hình Qdrant**.
2. **Cô lập chi nhánh.** Postgres: RLS với `SET LOCAL`. Qdrant: gateway bắt buộc chèn filter từ token, chặn truy cập thẳng. Đã thử 8 phép trên Postgres, thấy 4 đường rò (pool, view, SECURITY DEFINER, BYPASSRLS). Rủi ro còn lại: lỗi gateway hoặc cấu hình mạng; chưa có phép thử rò cho phía Qdrant.
3. **Dữ liệu nhạy cảm và quyền xoá.** Lịch sử giao dịch là dữ liệu nhạy cảm (NĐ 356/2025, Đ.4 k.1 điểm k). Vector tính từ giao dịch của một khách và gắn `customer_id` chưa khử nhận dạng (Luật 91/2025, Đ.2 k.1), nên được bảo vệ như dữ liệu gốc. Xoá theo yêu cầu (Đ.4 k.1 điểm d, Đ.14 k.1) thực hiện theo `customer_id` ở cả hai kho. Đo được `erasure_lag_p99_s` 0,276 s, 0 ghost, rất nhỏ so với hạn 20 ngày (NĐ 356, Đ.5 k.4): nút thắt nằm ở quy trình (tiếp nhận, xác minh, phản hồi trong 2 ngày làm việc), không ở kỹ thuật. Không còn trả về chưa phải đã mất khỏi đĩa: Postgres cần VACUUM, còn WAL và backup; Qdrant chờ optimizer gộp segment. Để đáp ứng Đ.14 k.3 cần thêm mã hoá, vòng đời backup và kiểm chứng dọn đĩa. Nếu thuộc ngoại lệ phòng, chống tội phạm (Đ.14 k.2, Đ.19 k.1 điểm b; cần pháp chế xác nhận) thì được giữ, phải thông báo cho khách (Đ.14 k.5), và vector chuyển sang kho cách ly, ra khỏi index tra cứu thường.
4. **Vận hành theo TT 09/2020** (chưa kiểm văn bản sửa đổi). Xếp hệ thống ít nhất cấp độ 3 vì phục vụ khách 24/7 (Đ.5 k.4 điểm c); cấp 4 nếu từ 10 triệu khách (k.5 điểm b). Giao dịch là "thông tin cá nhân" (Đ.4 k.3); đề xuất ngân hàng xếp vector vào "thông tin bí mật" (Đ.4 k.4), do đó mã hoá khi lưu (Đ.8 k.3). Sao lưu tự động hằng ngày, thử khôi phục hằng năm (Đ.22); log 3 tháng trực tuyến, 1 năm sao lưu (Đ.26); tài khoản dịch vụ gắn người chịu trách nhiệm (Đ.28). Thêm Qdrant là thêm một hệ thống phải làm đủ các việc trên.
5. **Rollback** (Đ.41). Giữ collection cũ song song; khi catch giảm thì chuyển alias về bản cũ (thời gian chuyển chưa đo). Nếu phải dựng lại ở 95 000 vector: `qd-int8` nạp 16,4 s và build 19,3 s (`state.json`); `pg-hnsw` build 58,6 s (`sweep.csv`). Quy mô thật lâu hơn nhiều.
6. **Giới hạn bằng chứng.** PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy độ khó; closed loop đánh giá thấp đuôi độ trễ; 100K vector nằm gọn trong RAM; bộ sinh tải chạy chung laptop với database; số đo dao động (B2) và có lượt hỏng (kết nối IPv6, máy đứng, chạy pin ở hai lượt dượt 21:15 và 21:17).

## Ghi chú dùng AI

- **Claude Code:** cài môi trường, gỡ lỗi, chạy các lệnh `lab.py`, commit, điền `race-config.json` 
