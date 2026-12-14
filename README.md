# SMoLK ECG 심방세동 분류 재현 실험

PhysioNet/CinC 2017 단일 유도 ECG 데이터로 SMoLK Small 모델을 실행하고, 논문에서 사용한 구간 단위 10-fold 분할과 원본 기록 단위 10-fold 분할을 비교한 프로젝트입니다.

> **재현 범위:** 공개 SMoLK 구현과 논문 설정을 참고해 Small 모델, 512 epoch, 10-fold를 실행했습니다. 논문 전체의 모든 모델 크기나 외부 테스트 실험을 재현한 것은 아닙니다.

## 결과 요약

각 값은 10개 fold의 평균 ± 표준편차입니다.

| 지표 | 논문 SMoLK Small | 구간 단위 분할 재현 | 기록 단위 분할 추가 실험 |
|---|---:|---:|---:|
| Macro-F1 | 0.637 ± 0.015 | 0.643 ± 0.014 | 0.636 ± 0.020 |
| 정상 AUC | 0.834 ± 0.008 | 0.834 ± 0.009 | 0.828 ± 0.015 |
| 심방세동 AUC | 0.934 ± 0.008 | 0.937 ± 0.005 | 0.930 ± 0.013 |
| 기타 리듬 AUC | 0.728 ± 0.014 | 0.730 ± 0.016 | 0.716 ± 0.017 |

구간 단위 분할은 하나의 원본 기록에서 나온 여러 구간이 학습과 평가에 함께 포함될 수 있습니다. 노트북에서 추가한 기록 단위 분할에서는 같은 기록의 구간이 양쪽에 섞이지 않도록 했습니다. 이 결과는 환자 단위 독립 검증을 보장하지 않습니다.

## 구현 요약

- 데이터: PhysioNet/Computing in Cardiology Challenge 2017, 잡음 제외
- 전처리: 원저자 `CinC()` 처리 흐름 사용, 64 Hz, 1–10 Hz 필터, 10초(640 샘플) 구간
- 모델: SMoLK Small, 길이 192·96·64 커널 각각 4개, 2,422개 파라미터
- 학습: AdamW, 초기 학습률 0.1에서 0까지 선형 감소, batch 1,024, 512 epoch
- 평가: 구간 단위 분할과 기록 단위 분할 각각 10-fold
- 실행 기록: Google Colab, Tesla T4 GPU, 약 63.5분

## 실행 방법

1. `SMoLK_ECG_재현_기록단위분할.ipynb`를 Google Colab에 올려 엽니다.
2. **런타임 → 런타임 유형 변경 → T4 GPU**를 선택합니다.
3. 첫 설정 셀에서 `SIZES = ['small']`, `SPLITS = ['original', 'record']`, `EPOCHS = 512`, `FOLDS = 10`인지 확인합니다.
4. **런타임 → 모두 실행**을 누릅니다.
5. 데이터가 자동으로 내려받아지지 않으면 PhysioNet에서 받은 `training2017.zip`을 업로드 모드로 제공합니다.
6. 실행이 끝나면 표·그래프와 fold별 결과가 런타임의 `SMoLK_record_e512` 아래 생성됩니다.

첫 실행에는 데이터 다운로드와 환경 준비가 필요하며, GPU·라이브러리 버전에 따라 결과와 실행 시간이 달라질 수 있습니다. 노트북은 원저자 코드의 `datasets.py`, `stats.py`를 지정한 커밋에서 내려받고 SHA-256 해시를 확인합니다. 기록 단위 분할 계산에는 scikit-learn 1.9.1을 별도 설치해 사용합니다.

## 발표자료와 수치 차이

제공된 노트북 실행 출력에서 기록 단위 분할의 심방세동 특이도는 **0.910 ± 0.008**로 확인됩니다. 발표자료에는 **0.910 ± 0.009**로 기재되어 있어 표준편차가 0.001 다릅니다. 이 README는 노트북 출력값을 옮겼습니다. 제출 전에 발표자료와 최종 보고서도 동일한 원본 fold 결과로 맞춰 주세요.

## 파일

- `SMoLK_ECG_재현_기록단위분할.ipynb`: 설정, 데이터 전처리, 학습, 비교표와 그래프 생성까지 포함한 실행 노트북
- 원시 ECG 데이터와 학습 산출물은 저장소에 넣지 않습니다. 노트북 실행 중 다운로드·생성됩니다.

## 참고 자료 및 출처

- 논문: S. F. Chen et al., “Sparse learned kernels for interpretable and efficient medical time series processing,” *Nature Machine Intelligence*, 2024. [DOI](https://doi.org/10.1038/s42256-024-00898-4)
- 원저자 SMoLK 코드: [SullyChen/SMoLK](https://github.com/SullyChen/SMoLK), 노트북에서 고정한 commit `4aa63d72d5fedb80bd5ba6a905dcc75f1cafd12`
- 데이터: [PhysioNet/Computing in Cardiology Challenge 2017](https://physionet.org/content/challenge-2017/1.0.0/)
- 이번 프로젝트는 원저자 저장소와 별개의 수업 재현·확장 실험입니다. 원저자 코드·논문·데이터의 라이선스와 인용 조건을 확인하고 사용하세요.


## 수행 내역

- **직접 구동:** Google Colab Tesla T4에서 SMoLK Small을 512 epoch·10-fold로 실행하고, 구간 단위와 기록 단위 결과를 집계했습니다.
- **수정:** 데이터 파일 읽기 순서를 고정하고 원본 기록 ID를 추적하도록 연결했습니다. fold 결과 저장·재개와 원저자 유틸리티의 commit/SHA-256 확인도 추가했습니다.
- **확장:** `StratifiedGroupKFold` 기반 기록 단위 10-fold 평가를 추가해 구간 단위 결과와 비교했습니다. 비교 표와 fold별 결과, 혼동행렬·ROC 그래프를 생성합니다.

## 공개 저장소

https://github.com/kang-min/iot-project2-smolk-portfolio


## 실행 환경 세부 버전

실행 기록 기준: Python 3.13.16, PyTorch 2.14.1+cu130, CUDA 13.0, Tesla T4, NumPy 2.4.6, SciPy 1.16.3, scikit-learn 1.6.1입니다. 기록 단위 fold 생성에는 노트북이 scikit-learn 1.9.1을 별도 설치해 사용합니다. Colab의 라이브러리 버전은 변경될 수 있으므로 실행 출력도 함께 확인하세요.
