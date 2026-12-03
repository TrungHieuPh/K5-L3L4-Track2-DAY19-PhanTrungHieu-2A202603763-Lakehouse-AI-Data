# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Phan Trung Hiếu   
- MSSV: 2A202603763
- Lớp: Track 2 - H202
- Repo bài nộp: https://github.com/TrungHieuPh/K5-L3L4-Track2-DAY19-PhanTrungHieu-2A202603763-Lakehouse-AI-Data
- Commit được nộp: bd58ebf
- Python, hệ điều hành và phiên bản dependency thực tế: ython: 3.14.3
Hệ điều hành: Microsoft Windows 10.0.26200.9974, Dependencies: pytest 8.4.2, numpy 2.0.2

## 2. Tóm tắt cách làm

Trong Lab 19, em triển khai các checkpoint M1–M5 bằng cách bổ sung logic vào `lab/src/template.py`, sử dụng engine mô phỏng Lakehouse được cung cấp trong `lab/src/lakehouse_engine.py`.

Cách tiếp cận chính là kiểm chứng từng hành vi thông qua các drill và đối chiếu kết quả với autograder, edge-case tests và frozen tests.

Các nội dung đã triển khai:

- **M1 – Time Travel và Run Manifest:** Tạo run manifest để lưu lại thông tin của một lần chạy, bao gồm snapshot ID, model ID, dimension, prompt version và index version. Khi cần kiểm tra dữ liệu lịch sử, hệ thống sử dụng snapshot ID trong manifest để đọc lại snapshot tương ứng thay vì thay đổi current snapshot.
- **M2 – Direct Path và Catalog:** Sử dụng `DirectPathTableReader` để kiểm tra khả năng đọc trực tiếp ở chế độ read-only. Các thao tác ghi được thực hiện thông qua catalog nhằm bảo đảm metadata và snapshot được cập nhật đúng quy trình.
- **M3 – Delete-But-Still-There:** Tách quá trình xóa thành ba bước: logical delete, expire snapshots và remove orphan files. Nhờ đó có thể phân biệt việc dữ liệu không còn xuất hiện trong kết quả truy vấn mới với việc file vật lý thực sự bị xóa.
- **M4 – Hash-Keyed Incremental Re-Embed:** Sử dụng khóa kết hợp `(chunk_hash, model_id, dimension)` để xác định vector đã tồn tại. Chỉ những nội dung chưa có vector tương ứng mới được embedding lại.
- **M5 – Partition Pruning:** Tạo partition spec với bucket theo depot và truncate theo region, sau đó sử dụng thông tin partition để loại bỏ những file không phù hợp trước khi đọc dữ liệu.

Kết quả kiểm tra cho thấy cả 5 checkpoint core đều đạt yêu cầu của autograder. Frozen integrity cũng được xác nhận với 17/17 file được bảo vệ giữ nguyên checksum.

**Giới hạn của mô hình triển khai:** Engine trong lab sử dụng metadata và dữ liệu JSON/JSONL để mô phỏng một số hành vi của Lakehouse/Iceberg. Embedder sử dụng deterministic hash-vector test double để kiểm tra tính nhất quán và số lần gọi embedding, không tải hoặc chạy mô hình Qwen3-Embedding-0.6B thực tế. Vì vậy, kết quả chứng minh logic của các checkpoint trong môi trường mô phỏng, không phải benchmark hiệu năng hay xác nhận triển khai production.

## 3. Kết quả và bằng chứng

Phần triển khai chính nằm tại:

- `../../lab/src/template.py`
- Engine mô phỏng: `../../lab/src/lakehouse_engine.py`
- Run manifest: `../../lab/results/run_manifest.json`
- Log core tests: `../../lab/results/pytest-core.txt`
- Log edge tests: `../../lab/results/pytest-edge.txt`

Các lệnh kiểm tra đã thực hiện:

```cmd
python lab/tools/check_frozen.py

python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"

python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
```

Kết quả thực tế:

| Hạng mục | Kết quả |
|---|---:|
| Frozen integrity | 17/17 protected files match |
| Autograder core | 8 passed, 2 deselected |
| Edge cases và frozen tests | 20 passed |

Tổng cộng có 28 test được thực thi và đều passed. Hai test bị deselect thuộc Stretch S1 do lệnh autograder sử dụng marker `not stretch`.

### M1 — Time Travel và Run Manifest

**Cách triển khai**

Trong `build_run_manifest()`, em tạo manifest lưu các thông tin cần thiết để xác định chính xác môi trường của một lần chạy:

- `run_id`
- `table`
- `snapshot_id`
- `model_id`
- `dimension`
- `prompt_version`
- `index_version`

Trong `run_time_travel_proof()`, chương trình tạo dữ liệu ở phiên bản v1, sau đó cập nhật thành v2. Manifest được ghi ra file và đọc lại để truy xuất snapshot lịch sử. Việc đọc snapshot cũ không làm thay đổi current snapshot của bảng.

**Kết quả quan sát được**

- Snapshot cũ trả về nội dung có mức `1.5%`.
- Snapshot latest trả về nội dung đã cập nhật có mức `2.0%`.
- Current snapshot vẫn là snapshot v2 sau khi đọc lại snapshot cũ.
- Manifest chứa đủ thông tin để xác định snapshot và các phiên bản model, prompt, index tương ứng.

**Kiểm tra**

```cmd
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
```

Test liên quan:
- `test_m1_run_manifest_pins_snapshot_model_prompt_and_index`
- `test_m1_time_travel_reconstructs_v1_from_manifest_without_rollback`

**Bằng chứng:** `lab/src/template.py`, `lab/results/run_manifest.json` và kết quả autograder core. Kết quả kiểm thử M1 nằm trong log core tests.

### M2 — Direct Path và Catalog

**Cách triển khai**

Trong `run_direct_vs_catalog_drill()`, em tạo bảng và ghi dữ liệu ban đầu thông qua catalog. Sau đó sử dụng `DirectPathTableReader` để đọc dữ liệu trực tiếp và kiểm tra khả năng từ chối thao tác ghi.

Khi cần thêm dữ liệu, chương trình sử dụng catalog thay vì ghi trực tiếp vào file hoặc metadata của bảng.

**Kết quả quan sát được**

- Direct path đọc được 8 dòng dữ liệu.
- Thao tác ghi trực tiếp bị từ chối và phát sinh `PermissionError`.
- Ghi thêm một dòng thông qua catalog thành công.
- Số dòng tăng từ 8 lên 9 và snapshot được cập nhật.

Kết quả này thể hiện sự khác biệt giữa việc đọc trực tiếp ở chế độ read-only và việc ghi dữ liệu thông qua cơ chế quản lý của catalog trong engine mô phỏng.

**Kiểm tra**

```cmd
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
```

Test liên quan:
- `test_m2_direct_path_blocks_writes_and_catalog_commits_atomically`

**Bằng chứng:** `lab/src/template.py` và kết quả autograder core.

### M3 — Delete-But-Still-There

**Cách triển khai**

Trong `run_delete_but_still_there_drill()`, em tách quá trình xóa dữ liệu thành ba thao tác độc lập:

1. **Logical delete:** Đánh dấu chunk đã bị xóa để không còn xuất hiện trong kết quả đọc latest.
2. **Expire snapshots:** Loại bỏ snapshot lịch sử theo chính sách giữ lại snapshot.
3. **Remove orphan files:** Dọn các file vật lý không còn được snapshot hợp lệ tham chiếu.

**Kết quả quan sát được**

Sau logical delete:

- Chunk không còn xuất hiện khi đọc latest.
- Snapshot cũ vẫn có thể đọc lại chunk.
- File vật lý chứa chunk vẫn còn tồn tại.

Sau expire snapshots:

- Snapshot cũ không còn đọc được thông qua API của catalog.
- File vật lý vẫn tồn tại trước khi thực hiện orphan cleanup.

Sau remove orphan files:

- File đã trở thành orphan được dọn khỏi hệ thống.
- Kiểm thử xác nhận file vật lý chứa chunk thu hồi không còn tồn tại.

Kết quả cho thấy logical delete, snapshot expiration và physical cleanup là ba giai đoạn khác nhau, không nên xem việc xóa khỏi kết quả truy vấn đồng nghĩa với việc file đã bị xóa vật lý.

**Kiểm tra**

```cmd
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
```

Test liên quan:
- `test_m3_logical_delete_hides_from_latest_but_keeps_prior_snapshot_and_file`
- `test_m3_expire_snapshots_and_orphan_cleanup_physically_purge_recalled_file`

**Bằng chứng:** `lab/src/template.py` và kết quả autograder core.

### M4 — Hash-Keyed Incremental Re-Embed

**Cách triển khai**

Trong `reembed_incremental()`, em sử dụng khóa kết hợp:

`(chunk_hash, model_id, dimension)`

Khóa này giúp xác định một vector có tương ứng với đúng nội dung, model và số chiều hay không.

Khi chạy incremental re-embedding, chương trình giữ lại các vector đã tồn tại và chỉ gọi embedder cho những khóa chưa có. Khi chuyển sang dimension khác, vector mới được tạo riêng, không ghi đè vector của dimension cũ.

**Kết quả quan sát được**

| Giai đoạn | Số lần gọi embedding |
|---|---:|
| Embedding dữ liệu ban đầu, dimension 64 | 8 |
| Incremental re-embedding sau khi có thay đổi nội dung | 2 |
| Tạo vector cho dữ liệu ở dimension 128 | 8 |
| **Tổng số hàng vector** | **18** |

Kết quả cuối cùng có đồng thời vector 64d và 128d. Việc thay đổi dimension không làm mất các vector cũ, đồng thời nội dung không thay đổi được tái sử dụng khi khóa tương ứng đã tồn tại.

**Kiểm tra**

```cmd
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
```

Test liên quan:
- `test_m4_incremental_reembed_only_embeds_changed_content_hashes`
- `test_m4_vector_coexistence_preserves_old_and_new_mrl_dimensions`

**Bằng chứng:** `lab/src/template.py` và kết quả autograder core.

**Giới hạn:** Embedder được sử dụng là deterministic hash-vector test double. Các con số 8, 2, 8 chứng minh cơ chế incremental và quản lý vector trong lab, không đại diện cho thời gian hoặc chất lượng embedding của mô hình AI thực tế.

### M5 — Partition Pruning

**Cách triển khai**

Trong `run_partition_pruning_drill()`, em tạo bảng với partition spec gồm:

- `depot_buckets: 4`
- `region_truncate: 2`

Dữ liệu được nhóm theo depot và ghi thành các file riêng. Khi truy vấn với điều kiện region prefix `HN` và depot `HN-CG`, chương trình sử dụng thông tin partition để xác định file có khả năng chứa dữ liệu phù hợp.

**Kết quả quan sát được**

- Tổng số file trong plan: 4.
- Số file bị pruning: ít nhất 2.
- Số file được scan nhỏ hơn tổng số file.
- Kết quả trả về đúng hai chunk:
  - `CHUNK-COD-01A`
  - `CHUNK-COD-01B`

Điều này cho thấy partition pruning giúp loại bỏ các file không phù hợp trước khi đọc dữ liệu, thay vì scan toàn bộ file.

**Kiểm tra**

```cmd
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
```

Test liên quan:
- `test_m5_partition_pruning_skips_non_matching_depot_and_region_files`

**Bằng chứng:** `lab/src/template.py` và kết quả autograder core.

**Giới hạn:** Bucket và truncate trong bài lab là các phép biến đổi mô phỏng để quan sát hành vi pruning. Kết quả không chứng minh khả năng tương thích hoàn toàn với partition transform của Iceberg production.

### Stretch S1 — v2→v3 (tùy chọn, +5 điểm)

Em chưa thực hiện xác nhận Stretch S1 trong lượt kiểm thử hiện tại.

Hai test S1 đã bị deselect khi chạy lệnh core:

- `test_s1_iceberg_v2_to_v3_upgrade_creates_puffin_dv_and_preserves_time_travel`
- `test_s1_v2_and_v3_time_travel_diff_matches_deleted_chunk`

Do đó, em không ghi nhận Stretch S1 là đã hoàn thành và không tính điểm bonus +5 vào kết quả core. Hai test này cần được chạy riêng nếu muốn xác nhận phần stretch.

## 4. Quyết định kỹ thuật

Một quyết định kỹ thuật quan trọng trong bài lab là sử dụng khóa kết hợp `(chunk_hash, model_id, dimension)` để quản lý vector embedding thay vì chỉ sử dụng `chunk_id`.

**Lý do lựa chọn**

Một chunk có thể thay đổi nội dung theo thời gian. Nếu chỉ dựa vào `chunk_id`, hệ thống có thể không phân biệt được vector cũ và vector được tạo từ nội dung mới. Ngoài ra, cùng một nội dung có thể cần được embedding bằng các model hoặc dimension khác nhau.

Vì vậy, khóa kết hợp giúp xác định chính xác vector theo ba yếu tố:

- Nội dung thực tế thông qua `chunk_hash`.
- Mô hình embedding thông qua `model_id`.
- Số chiều vector thông qua `dimension`.

**Đầu vào và đầu ra**

Đầu vào gồm danh sách chunk, model ID, dimension và các vector đã tồn tại.

Đầu ra là danh sách vector sau khi xử lý: vector đã tồn tại được giữ lại, còn những khóa chưa có sẽ được tạo mới.

Kết quả kiểm thử cho thấy lần chạy đầu tạo 8 vector, lần incremental chỉ tạo thêm 2 vector và khi chuyển dimension 128 tạo thêm 8 vector. Tổng cộng có 18 hàng vector, đồng thời giữ được cả 64d và 128d.

**Đánh đổi**

Cách làm này cần lưu trữ và quản lý nhiều vector hơn khi nội dung hoặc cấu hình embedding thay đổi. Tuy nhiên, nó tránh việc embedding lại không cần thiết và cho phép nhiều phiên bản vector cùng tồn tại trong quá trình chuyển đổi.

**Phân biệt với production**

Trong production, việc quản lý embedding còn cần xem xét model version, pipeline version, trạng thái dữ liệu, chính sách xóa và khả năng đồng bộ với vector database. Trong bài lab, em chỉ kiểm chứng nguyên tắc quản lý khóa và incremental embedding bằng engine mô phỏng và deterministic test double.

## 5. Khó khăn và cách xử lý

Trong quá trình hoàn thiện bài lab, em tập trung kiểm tra tính đúng đắn của từng checkpoint và bảo đảm các file được bảo vệ không bị thay đổi.

Các nội dung được kiểm chứng gồm:

- Đọc snapshot lịch sử mà không làm thay đổi current snapshot.
- Phân biệt thao tác đọc trực tiếp và ghi thông qua catalog.
- Phân biệt logical delete, expire snapshot và xóa file vật lý.
- Tránh embedding lại những nội dung đã có vector tương ứng.
- Kiểm tra partition pruning thông qua số lượng file bị bỏ qua và kết quả chunk trả về.

Sau khi hoàn thiện, em chạy lại frozen integrity, autograder core và edge-case tests. Kết quả:

```text
FROZEN OK: 17/17 protected files match.

8 passed, 2 deselected in 2.95s

20 passed in 16.30s
```

Không có test thất bại trong ba lệnh kiểm tra cuối cùng. Hai test bị deselect thuộc nhóm Stretch S1, không phải lỗi của các checkpoint core.

Em chưa có log ghi nhận đầy đủ một lỗi triển khai cụ thể cùng quá trình tái hiện và sửa lỗi, vì vậy không đưa ra một lỗi giả định trong báo cáo.

## 6. Tự đánh giá và sử dụng AI

### 6.1. Tự đánh giá

Qua kết quả kiểm thử, em đánh giá các checkpoint core M1–M5 đã đáp ứng các hành vi được autograder kiểm tra.

| Nội dung | Kết quả tự đánh giá | Bằng chứng |
|---|---|---|
| M1 – Run Manifest và Time Travel | Đạt | 2 test M1 passed |
| M2 – Direct Path và Catalog | Đạt | 1 test M2 passed |
| M3 – Delete-But-Still-There | Đạt | 2 test M3 passed |
| M4 – Incremental Re-Embed | Đạt | 2 test M4 passed |
| M5 – Partition Pruning | Đạt | 1 test M5 passed |
| Frozen integrity | Đạt | 17/17 protected files match |
| Edge cases và frozen tests | Đạt | 20 tests passed |
| Stretch S1 | Chưa xác nhận | 2 test bị deselect |

Em nhận thấy phần cần phân biệt rõ nhất là kết quả mô phỏng trong lab và khả năng triển khai thực tế. Các test chứng minh hành vi của engine được cung cấp, nhưng chưa chứng minh hệ thống có thể thay thế trực tiếp một Lakehouse/Iceberg production hoặc sử dụng embedding model thực tế.

*Lưu ý:* Khi hoàn thiện bản nộp, cần đối chiếu từng CP với nội dung chính xác trong `docs/RUBRIC.md` để bổ sung mã CP và ghi rõ tiêu chí nào chưa đạt hoặc chưa được kiểm chứng. Không tự suy diễn mã CP khi chưa đối chiếu rubric.

### 6.2. Sử dụng AI

Em sử dụng AI như một công cụ hỗ trợ trong quá trình học và kiểm tra bài lab, với các mục đích:

- Hỗ trợ giải thích các khái niệm như snapshot, Time Travel, logical delete, orphan cleanup, incremental embedding và partition pruning.
- Hỗ trợ phân tích yêu cầu của từng checkpoint và xác định các hành vi cần kiểm chứng.
- Hỗ trợ đọc kết quả test, đối chiếu assertion với logic triển khai và giải thích nguyên nhân của kết quả.
- Hỗ trợ rà soát nội dung báo cáo, cách trình bày bằng chứng và giới hạn kỹ thuật.

AI không được xem là bằng chứng thay thế cho kết quả chạy thực tế. Em tự chạy các lệnh kiểm tra trong môi trường lab, đọc kết quả trả về và đối chiếu với source code, autograder cũng như frozen tests trước khi ghi nhận trạng thái hoàn thành.

## 7. Tài liệu tham khảo

Các tài liệu được sử dụng trong quá trình thực hiện:

1. `README.md` – Hướng dẫn tổng quan và cách sử dụng repository.
2. `docs/RULES.md` – Các quy tắc và giới hạn khi thực hiện bài lab.
3. `docs/CHECKPOINTS.md` – Mô tả mục tiêu và hành vi cần đạt của các checkpoint.
4. `docs/SUBMISSION.md` – Hướng dẫn kiểm thử và yêu cầu nộp bài.
5. `lab/src/lakehouse_engine.py` – Engine mô phỏng được cung cấp trong bài lab.
6. `lab/tests/autograder/test_lab.py` – Các kiểm thử cho M1–M5 và Stretch S1.
7. `lab/tests/test_edge_cases.py` và `lab/tests/test_frozen.py` – Các kiểm thử bổ sung và kiểm tra tính toàn vẹn.

Các nguồn trên thuộc repository của bài lab. Báo cáo không sử dụng số liệu benchmark hoặc kết quả production từ nguồn bên ngoài.