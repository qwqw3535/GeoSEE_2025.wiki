# GeoSEE 2026 Refactor 실행 가이드 (한국어)

이 문서는 refactoring 이후의 **GeoSEE_2026** 저장소를 기준으로 작성되었습니다.

- Source repository: https://github.com/donggyu-lee1/GeoSEE_2026
- Legacy/wiki repository: https://github.com/donggyu-lee1/GeoSEE_2025/wiki

GeoSEE 2026은 기존 0-3 단계 흐름을 유지하되, 실행 파일명과 내부 구조를 정리했습니다. 핵심 로직은 `src/geosee/` 패키지에 있고, repo root의 숫자 스크립트는 호환용 진입점입니다.

## 1. 설치

```bash
git clone https://github.com/donggyu-lee1/GeoSEE_2026.git
cd GeoSEE_2026
bash scripts/setup_env.sh
micromamba activate geosee
```

`config/local.ini`가 없으면 `scripts/setup_env.sh`가 `config/example.ini`에서 생성합니다. API key와 로컬 데이터 경로는 `config/local.ini`에 넣습니다. 이 파일은 Git에 올라가지 않습니다.

설정 확인은 다음 명령으로 합니다.

```bash
python -m geosee.cli --config config/local.ini validate
```

## 2. 기본 실행 흐름

### Step 0. GeoJSON 전처리

ADM boundary GeoJSON에서 location/proxy용 geometry 파일을 만듭니다.

```bash
python 0_preprocess.py \
  --config config/local.ini \
  --ccode PRK \
  --input-geojson preprocessing/PRK.geojson
```

기본 산출 위치:

```text
preprocessing/{ccode}.geojson
preprocessing/{ccode}.pkl
data/proxy/{ccode}_loc.pickle
data/proxy/{ccode}_geom.pickle
```

### Step 1. Module selection

LLM에게 어떤 proxy module을 쓸지 고르게 합니다.

```bash
python 1_module_selection.py \
  --config config/local.ini \
  --ccode PRK \
  --target GRDP \
  --model gpt-5-mini
```

기본 산출 위치:

```text
selected_modules/{ccode}_{target}_{model}.json
```

JSON schema는 기존과 동일합니다.

```json
{"s_modules": ["get_address(Loc)", "get_area(Loc)"]}
```

### Step 2. Paragraph extraction

선택된 module과 proxy data를 사용해 각 지역별 자연어 paragraph를 만듭니다.

```bash
python 2_extract_paragraph.py \
  --config config/local.ini \
  --ccode PRK \
  --timeline 2019 \
  --zoom-level 14 \
  --target GRDP \
  --model gpt-5-mini
```

기본 산출 위치:

```text
extracted_paragraphs/{runtime_ccode}_{timeline}.csv
```

CSV schema:

```text
area_id,desc
```

특정 지역만 처리하려면:

```bash
python 2_extract_paragraph.py ... --area-ids PRK.4.7_1 PRK.4.5_1
```

### Step 3. LLM inference

paragraph와 label을 사용해 target variable을 예측합니다.

```bash
python 3_inference.py \
  --config config/local.ini \
  --ccode PRK \
  --timeline 2019 \
  --target-var GRDP \
  --model gpt-5-nano \
  --paragraphs extracted_paragraphs/NK/PRK_GRDP_PRK_adm2_2019_paragraph_output.csv \
  --labels data/label/PRK_GRDP_2019.csv \
  --iterations 3
```

기본 산출 위치는 repo root의 legacy-compatible 폴더입니다.

```text
results/
COT_reasoning/
results_excel/
results_plot/
```

주요 산출물:

```text
results/{ccode}_{model}_{target_var}_{timeline}_iteration_{i}.csv
COT_reasoning/{ccode}_{target_var}_{model}_iteration_{i}.csv
results_excel/{ccode}_{model}_{target_var}_{timeline}.csv
results_plot/{ccode}_{model}_{target_var}_{timeline}_iteration_{i}.png
```

`results` schema:

```text
area_id,score,ground_truth
```

`COT_reasoning` schema는 legacy와 맞추기 위해 pandas index를 포함합니다.

```text
Unnamed: 0,desc
```

`results_excel` metric columns:

```text
spearman_corr_mean
spearman_corr_std
pearson_corr_mean
pearson_corr_std
r2_mean
r2_std
test_rmse_mean
test_rmse_std
```

## 3. inference 변경점

Refactor 이후 inference는 다음 방식으로 동작합니다.

- `paragraphs` 기준으로 모든 `area_id`를 처리합니다.
- `labels`와 inner join하지 않습니다.
- label에만 있는 area_id와 paragraph에만 있는 area_id는 시작 시 warning으로 출력합니다.
- label이 있는 row는 metric 계산에 사용됩니다.
- label이 없는 row도 prediction row로는 남을 수 있습니다.
- `--targets`는 제거되었습니다.
- `--iter-num`은 제거되었습니다.
- 반복 실험 횟수는 `--iterations`로 지정하며 기본값은 3입니다.
- iteration은 순차 실행입니다.
- 진행률은 `tqdm`으로 표시됩니다.
- 빈 LLM 응답 또는 숫자 파싱 실패는 legacy처럼 `score=-1`로 저장됩니다.

## 4. 기본 input/output 경로

`--paragraphs`, `--labels`, `--output-dir`는 optional입니다.

기본값:

```text
--paragraphs  extracted_paragraphs/{ccode}_{target_var}_{timeline}.csv
--labels      data/label/{ccode}_{target_var}.csv
--output-dir  .
```

`--output-dir .` 기준으로 산출물은 repo root의 `results/`, `COT_reasoning/`, `results_excel/`, `results_plot/`에 생성됩니다.

## 5. Proxy extraction 단독 실행

단일 area_id의 proxy 값을 확인하려면:

```bash
python extract_proxy.py \
  --config config/local.ini \
  --ccode KOR_16 \
  --timeline 2021 \
  --zoom-level 16 \
  --area-id 26110 \
  --image-dataset-name KOR_16_18966
```

기본 output directory는 `data/proxy`입니다.

## 6. Sentinel satellite preprocessing

Sentinel/GEE TIFF preprocessing은 별도 폴더에 있습니다.

```text
sentinel_preprocess_codes/
  01_merge_tiffs.py
  02_normalize_tiffs.py
  03_generate_tiles.py
  04_copy_tiles_to_adm2.py
  run_all.py
```

전체 실행 예시:

```bash
python sentinel_preprocess_codes/run_all.py \
  --raw-tif-dir /path/to/gee_tiffs \
  --geojson preprocessing/PRK_14_20x10_2024.geojson \
  --output-root /path/to/output \
  --dataset-name PRK_14_20x10_2024 \
  --zoom 14 \
  --workers 16
```

산출 구조:

```text
{output_root}/{dataset_name}/01_merged/merged.tif
{output_root}/{dataset_name}/02_normalized/merged.tif
{output_root}/{dataset_name}/03_tiles/merged/{z}/{x}/{y}.png
{output_root}/{dataset_name}/04_adm2/{ADM1}/{ADM2}/{y}_{x}.png
```

## 7. Git/shared repository cleanup policy

공유용 GeoSEE_2026 repo에서는 다음을 정리했습니다.

- legacy/old 실험 자료는 active tree에서 제거했습니다.
- smoke/report/evidence generation 관련 오래된 코드는 제거했습니다.
- generated artifacts는 `.gitignore`에서 제외합니다.
- large GeoTIFF는 GitHub에 올리지 않고 별도 전달합니다.
- active code는 `src/geosee/`와 root compatibility scripts 중심입니다.

## 8. 자주 생기는 문제

### `config/local.ini` 없음

```bash
cp config/example.ini config/local.ini
```

이후 API key와 path를 채웁니다.

### `resources/global_geotiff/` 없음

대용량 raster는 git에 포함하지 않습니다. 필요한 서버/스토리지에서 별도로 연결하거나 복사합니다.

### inference가 오래 걸림

LLM 호출은 순차 실행입니다. 긴 실험은 tmux에서 실행하는 것을 권장합니다.

```bash
tmux new -s geosee_infer
python 3_inference.py ...
```
