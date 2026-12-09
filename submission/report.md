# Báo cáo Day 21 · DMS — Gán nhãn và kiểm tra chất lượng

Ngày chạy: 09/12/2026 · Phiên bản: `dms_lab 1.1.0`, guideline `dms-lab-v1.1`, Python 3.11.0, FFmpeg 9.1, Windows 11.

## 1. Phạm vi và trạng thái

| Phần | Trạng thái |
|---|---|
| Môi trường (`preflight --cvat off`) | 15 kiểm tra, **0 FAIL**, 1 WARN (chưa có `data/manifests/clips.csv` vì chưa giải nén gói nhóm). |
| Test tự động (`pytest -q`) | **84 passed, 1 skipped** (test live cần `DMS_LIVE=1`). Sửa một lỗi tương thích Windows trong test: `read_text()` đọc HTML theo codepage cp1258 → thêm `encoding="utf-8"`. |
| Diễn tập offline (`demo rehearse --mode offline`) | **PASS**. Flag 4 → 2 (resolved 2, new 0, remaining 2); quyết định Rework (batch) → Release. Chỉ chứng minh pipeline, không phải kết quả live. |
| Quy trình before → review → after → agreement → QC | Chạy đầy đủ trên bộ fixture công khai `fixtures/public` (clip `fx01`, 120 frame, 2 ảnh anchor). Kết quả ở `submission/practice_fixtures/`. |
| Gán nhãn thật trên CVAT (3 clip + 12 ảnh, bản overlap c1) | **Chưa làm**: máy chưa có gói `day21-gXX-package.zip` và CVAT/Docker chưa chạy. Các mục `manifest/`, `exports/`, `normalized/`, `qc/` của bài nộp chính sẽ được sinh lại bằng đúng các lệnh trong `submission/README.md` khi có gói và nhãn của nhóm. |

Mọi số liệu dưới đây là số đo thật từ lượt chạy trên fixture tổng hợp, không phải số liệu nhãn của nhóm.

## 2. Số liệu trước / sau (fixture `fx01`)

Lượt 1 = `fixtures/public/corrupt` (có 7 lỗi gieo C1–C7), lượt 2 = `fixtures/public/clean` (sau sửa).

| Chỉ số | Trước | Sau |
|---|---:|---:|
| Tổng flag `check` | 8 (error 5, review 3, blocker 0) | **0** |
| Khớp `expected.json` | 8/8 issue_id trùng khớp | 0 = `[]` |
| Tầng A — frame state (n = 120) | 7 lỗi xác nhận = **5,8 %** | 0 % |
| Tầng A — điểm landmark (n = 100) | 10 lỗi xác nhận = **10,0 %** | 0 % |
| Tầng B — event (n = 1) | 1 lỗi = **100 %** | 0 % |
| Quyết định QC | **Rework (batch)** — tầng B > 10 % | **Release** — mọi tầng ≤ 5 %, review xong |

Mẫu số tách riêng từng tầng, không cộng dồn. 7 lỗi state = 3 frame `eye` tổng hợp sai (10–12) + 4 frame `gaze=unknown`
thiếu lý do (5–8). 10 lỗi landmark = điểm 20 NaN + điểm 27 bị xoá + 8 điểm `moitrong` outside thiếu `visibility_reason`.

`compare` giữa bản sau (reference) và bản trước (`qc/agreement.json`): frame error rate 15,5 % (17/110 frame),
`eye` κ = 0,92, `eyes_closed_event` κ = 0,83 (recall lớp true 0,75), event eyes_closed tIoU = 0,75 (end lệch 5 frame,
vượt dung sai 3 frame), landmark 2/100 điểm lỗi. Đây là **độ đồng thuận giữa hai phiên bản**, không phải accuracy so với gold.

## 3. Ca khó và cách phân xử

| Flag | Bằng chứng | Quyết định |
|---|---|---|
| `EVENT_DURATION` 30–44 + `EVENT_STATE_CONFLICT` 45–49 | `eye=closed` liên tục 30–49 (20 frame) nhưng event chỉ true 15 frame. 15 frame = 0,5 s **chưa đủ** ngưỡng > 0,5 s. | Lỗi biên, không phải chớp mắt: kéo event tới 49, đặt `false` ở 50 → 20 frame ≥ 16. Hai flag là một lỗi gốc. |
| `EYE_AGGREGATE_MISMATCH` 10–12 | left = closed, right = open, nhưng `eye=closed`. | Theo §4.1, closed + open → `eye=unknown` + `review_reason=asymmetric`. Đã sửa. |
| `UNKNOWN_NO_REASON` 5–8 (`gaze`) | Mặt không bị che, bản reference là `road`. | Lỗi thật (quên gán), không phải ca mơ hồ → `gaze=road`. |
| C3 — `gaze=unknown` trong đoạn khẩu trang, `review_reason=occlusion` | Không có flag. | **Hợp lệ** theo guideline. `compare` vẫn tính 5 frame này là bất đồng (`road→unknown`) vì reference ghi `road` — ví dụ cho thấy bất đồng ≠ lỗi; khi phân xử giữ quy tắc "không đoán khi bị che". |
| `OUTSIDE_REASON` + `VISIBILITY_MIN` (`moitrong`, ảnh f70) | Môi trong sau khẩu trang, 8 điểm outside, `visibility_reason=none`. | `OUTSIDE_REASON`: lỗi thật → `visibility_reason=mask`. `VISIBILITY_MIN`: **false positive** — không có căn cứ ước lượng thì cả cụm outside là đúng; flag tự hết khi có lý do. |
| `MISSING_POINT_ID` 27, `INVALID_COORD` 20 (ảnh f20) | Điểm bị xoá thay vì đặt `outside`; điểm visible có tọa độ NaN. | Lỗi thật: khôi phục điểm 27, đặt lại tọa độ điểm 20. Không bao giờ xoá điểm hay đặt (0,0). |

Toàn bộ 8 dòng có `status`, `decision`, `evidence_ref` trong `practice_fixtures/qc/review_log.csv`
(7 `fixed`, 1 `false_positive`). Phiếu QC 15 mục A1–A8, B1–B7 đã điền trong `practice_fixtures/qc/qc_form.csv`.

Demo offline cho thêm hai ca khó đáng chú ý: event chạm biên clip 466–479 giữ `accepted_pending` (partial_event,
không tính positive), và `VISIBILITY_MIN` ở frame 455 là false positive.

## 4. Hạn chế

1. **Chưa có nhãn của nhóm.** Mọi số ở mục 2–3 đến từ fixture tổng hợp do giảng viên gieo lỗi; lỗi gieo rời rạc, dễ hơn lỗi thật (nhập nhằng half/closed, biên yawn, mặt nghiêng trên ảnh LaPa).
2. **Mẫu số nhỏ.** Tầng event chỉ có n = 1, nên 1 lỗi = 100 % và quyết định Rework (batch) là do cỡ mẫu chứ không
   phải chất lượng tổng thể. Với dữ liệu thật cần ≥ 9 event (3 clip) và báo khoảng tin cậy.
3. **Checker chỉ đo cấu trúc/luật**, không đo accuracy (`accuracy: not_evaluated`); 0 flag không chứng minh nhãn đúng.
   NME landmark của lượt trước là `nan` vì tọa độ NaN của điểm 20 lọt vào phép trung bình — khi so dữ liệu chưa sạch
   nên đọc `point_error_rate` (2 %), không đọc NME.
4. **Cách đếm lỗi landmark** (tính 8 điểm thiếu lý do là 8 lỗi) là lựa chọn của reviewer; nếu đếm theo cụm, tầng
   landmark là 3 % thay vì 10 %. Quyết định không đổi vì tầng event đã quyết định Rework.
5. **Đồng thuận ≠ chính xác.** `compare` chỉ so hai bản; bất đồng ở đoạn che (C3) cho thấy cần phân xử theo guideline,
   không theo đa số.
6. Bản số liệu này chưa chạy với CVAT live, chưa kiểm link "open job/frame" trong `report.html`.
