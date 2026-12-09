# Bài nộp Day 21 · DMS

Phiên bản: **dms_lab 1.1.0**, guideline **dms-lab-v1.1**, CVAT Community **2.75.0** (bản khuyến nghị; chưa chạy trong lượt này),
Python 3.11.0, FFmpeg 9.1, Windows 11.

Báo cáo: [report.md](report.md). Lượt chạy pipeline trên fixture công khai: [practice_fixtures/](practice_fixtures/).

## Lệnh đã chạy (tái lập được, từ gốc repo)

```sh
python -m pip install -r requirements.txt
python -m dms_lab preflight --cvat off
python -m pytest -q
python -m dms_lab demo rehearse --mode offline

# Lượt luyện tập trên fixture fx01: before = corrupt, after = clean
python -m dms_lab normalize --input fixtures/public/corrupt --manifest fixtures/public/manifest --out work/fx_before
python -m dms_lab check --input work/fx_before --out reports/fx_before
python -m dms_lab normalize --input fixtures/public/clean --manifest fixtures/public/manifest --out work/fx_after
python -m dms_lab check --input work/fx_after --out reports/fx_after
python -m dms_lab compare --ref work/fx_after --pred work/fx_before --intersect --out qc/fx_agreement.json
python -m dms_lab qc --input qc/fx_qc_input_after.yaml --before qc/fx_qc_input_before.yaml --out qc/fx_qc_summary.json
python -m dms_lab qc --form-template qc/fx_qc_form.csv --manifest fixtures/public/manifest
```

File YAML đầu vào của `qc` được lưu trong `practice_fixtures/qc/qc_input_{before,after}.yaml`.

## Lệnh cho bài nộp chính (khi có gói nhóm và CVAT)

```sh
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1 --apply            # B: c2, C: c3
python -m dms_lab create-tasks --clips c1 --replica 2 --apply # người gán độc lập
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

## Đóng góp

Nhóm điền mã thành viên đã phân ở đầu buổi (cần ít nhất 3 thành viên có phần việc).

| Thành viên | Vai | Đóng góp |
|---|---|---|
| Hoàng Duy Vương - 2A2020603350 | Annotator A | Gán c1 |
| Hoàng Duy Vương - 2A2020603350 | Annotator B | Gán c2 |
| Hoàng Duy Vương - 2A2020603350 | Annotator C | Gán c3 |
| Hoàng Duy Vương - 2A2020603350 | Annotator độc lập / reviewer | Gán c1-r2, phân xử bất đồng |
| Hoàng Duy Vương - 2A2020603350 | QC / report | Chạy pipeline, review flag fixture, viết report.md |
