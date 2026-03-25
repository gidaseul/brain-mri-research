# Brain MRI Research

학부연구생 기간 동안 진행한 `Brain MRI` 기반 3D 영상 분류 연구를 공개용으로 재구성한 저장소입니다.  
이 프로젝트는 `ResNet3D-18`을 기본 모델로 두고, 입력 볼륨을 어떤 방식으로 정리하고, 3D feature를 어떻게 학습시키며, `CAM(Class Activation Map)`으로 어떤 영역을 확인했는지를 중심으로 정리한 연구 기록입니다.

## Research Snapshot

- Period: `2024.06.24 ~ 2025.02.03`
- Domain: `Brain MRI`, `3D Medical Imaging`, `Deep Learning`
- Baseline Model: `ResNet3D-18`
- Extended Experiments: `3-class classification`, `DenseNet comparison`, `CAM visualization`
- Public Scope: 연구 개요, 실험 구조, 시각화 결과, 프로젝트 정리

## Project Focus

이 프로젝트는 의료 지식 자체를 깊게 설명하는 것보다, `3D 입력을 어떻게 모델에 넣고`, `어떤 feature를 학습하며`, `어떤 방식으로 분류 결과를 만들었는지`를 중심으로 정리합니다.

핵심 질문은 다음과 같습니다.

- `ResNet3D-18`이 3D 볼륨 분류의 안정적인 기준 모델이 될 수 있는가
- 입력 정렬과 전처리가 모델 feature 학습 안정성에 어떤 영향을 주는가
- binary classification과 3-class classification을 어떻게 분리해 실험했는가
- CAM으로 모델이 주목한 feature map 영역을 확인할 수 있는가

## Core Approach

```mermaid
flowchart LR
    A["MRI Volume"] --> B["Preprocessing Candidates"]
    B --> C["3D Input Tensor"]
    C --> D["ResNet3D-18 Baseline"]
    D --> E["2-class / 3-class Classification"]
    E --> F["Metric Review"]
    F --> G["CAM Visualization"]
    G --> H["Research Iteration"]
```

## What Was Done

### 1. Baseline Model

기본 모델은 `ResNet3D-18`입니다.  
2D 슬라이스 단위가 아니라 `3D volumetric input`을 직접 학습하는 구조를 기준선으로 두고, 이후 실험을 확장했습니다.

선정 이유:

- MRI는 깊이 방향 정보가 중요한 3차원 데이터
- `ResNet` 계열은 residual connection 덕분에 비교적 안정적인 학습이 가능
- 구조가 과도하게 무겁지 않아 실험 반복과 비교 기준선으로 적합

### 2. Input Representation

모델은 단순한 표 형태 feature가 아니라 `3D volume tensor` 자체를 입력으로 받아 feature를 학습합니다.

정리된 입력 원리는 다음과 같습니다.

- 원본 볼륨을 읽어 3차원 텐서로 변환
- 불필요한 배경 변동을 줄이기 위해 전처리 후보를 비교
- 입력 크기를 학습 가능한 고정 크기로 맞춤
- `1-channel 3D tensor`를 `Conv3d` 기반 네트워크에 전달

발표자료와 노트북 기준으로 확인되는 대표 입력 설정은 다음과 같습니다.

- Raw volume shape example: `240 x 256 x 208`
- Model input size: `128 x 128 x 128`

즉, 이 프로젝트는 사람이 직접 feature를 설계하는 방식보다는, 입력 볼륨을 표준화한 뒤 네트워크가 공간 패턴을 직접 학습하도록 구성되어 있습니다.

### 3. What Features The Model Learns

공개 가능한 범위에서 정리된 전처리 검토 포인트는 다음과 같습니다.

- `Skull Stripping` 적용 여부
- `ACPC alignment` 등 정렬 품질
- `T1 / T2 / Flair` 시퀀스 조합
- Bounding box / crop 후보 검토
- 3D volume resize 및 입력 텐서화

모델이 학습하는 feature는 대략 다음 범주로 이해할 수 있습니다.

- 슬라이스 하나가 아니라 여러 슬라이스에 걸쳐 이어지는 `3D spatial continuity`
- 국소적인 intensity pattern과 구조 변화
- residual block을 거치며 축적되는 고수준 feature map
- 마지막 layer 근처에서 분류와 직접 연결되는 activation pattern

핵심 인사이트는, feature 자체보다도 feature를 안정적으로 보이게 만드는 입력 표준화가 성능에 매우 큰 영향을 준다는 점이었습니다.

### 4. Learning And Classification Principle

- `ResNet3D-18` 2-class classification
- `ResNet3D-18` 3-class classification
- `DenseNet` 계열 비교 실험
- `CAM` 기반 시각화 및 해석

노트북 기준 학습 원리는 다음과 같습니다.

- 초기 `Conv3d(7x7x7)` + `BatchNorm3d` + `MaxPool3d`
- 여러 개의 `BasicBlock3D` residual stack
- `Dropout3d`를 포함한 feature regularization
- binary task는 `BCEWithLogitsLoss`
- 3-class task는 `CrossEntropyLoss`
- optimizer는 `Adam`

실험 메모 기준 설정 예시는 다음과 같습니다.

- `batch_size=8` for 2-class
- `batch_size=4` for 3-class
- `lr=4e-5` or `1e-4`
- `weight_decay=1e-4`
- `epochs=20`

간단히 말하면, 모델은 3D 볼륨을 받아 residual block을 통해 계층적인 feature를 만들고, 최종 activation을 바탕으로 클래스 점수를 출력합니다.

## Demo & Results

### CAM Example

모델이 주목한 영역을 CAM 기반으로 시각화한 결과 예시입니다.

![MRI CAM Example](assets/mri_cam_example_slice_116.png)

### CAM Video Preview

실제 결과 영상에서 일부를 추려 만든 프리뷰 GIF입니다.

![MRI CAM Video Preview](assets/output_video_preview.gif)

원본 영상 파일: [output_video.mp4](assets/output_video.mp4)

### Result Interpretation

- CAM을 통해 모델이 실제로 뇌 영역을 보고 판단하고 있는지 점검했습니다.
- 단순 score 개선보다 `explainability`를 같이 확인한 점이 이 프로젝트의 중요한 포인트입니다.
- 입력 정렬/전처리 품질이 결과 해석 가능성과 성능 안정성 모두에 영향을 주었습니다.

## Training Snapshot

공개 가능한 범위에서 정리한 대표 실험 설정과 결과 요약입니다.  
여기서는 데이터셋 이름이나 출처보다, `어떤 구조로 학습했고 어떤 지표를 봤는지`만 남겼습니다.

| Item | Value |
|---|---|
| Baseline model | `ResNet3D-18` |
| Input size | `128 x 128 x 128` |
| Main task | `Binary classification` |
| Extended task | `3-class classification` |
| Loss | `BCEWithLogitsLoss`, `CrossEntropyLoss` |
| Optimizer | `Adam` |
| Example learning rate | `1e-4` |
| Example batch size | `8` |
| Example epoch | `50` |

주차 발표 자료 기준으로 확인된 대표 지표 예시는 다음과 같습니다.

| Setting | Accuracy | F1 Score | ROC-AUC |
|---|---:|---:|---:|
| Binary experiment A | `0.8936` | `0.3590` | `0.7773` |
| Binary experiment B | `0.8165` | `0.5238` | `0.7883` |

위 수치는 공개용 연구 요약을 위한 값이며, 내부 실험 버전명이나 데이터 분할 이름은 포함하지 않았습니다.

## My Contribution

이 프로젝트에서 중점적으로 수행한 부분은 다음과 같습니다.

- `ResNet3D-18` 기반 실험 정리 및 리팩토링
- 2-class / 3-class 분류 실험 구조 정리
- 입력 전처리 후보와 모델 입력 파이프라인 비교
- CAM 결과 생성 및 시각화 결과 정리
- 연구 내용을 GitHub 공개용 문서 형태로 재구성

## Repository Structure

```text
brain-mri-research/
├── README.md
├── assets/
│   ├── mri_cam_example_slice_116.png
│   ├── output_video_preview.gif
│   ├── output_video.mp4
│   └── mri_module_distribution.png
└── docs/
    └── research-summary.md
```

## Public Release Policy

이 저장소는 공개용으로 재구성된 버전이며, 아래 항목은 의도적으로 제외했습니다.

- 환자/실험 메타데이터 CSV
- 원본 MRI 볼륨 데이터
- 민감한 경로 정보가 포함된 내부용 실험 파일
- 연구실 내부 관리용 자료

즉, 이 저장소는 `공개 가능한 연구 개요 + 결과 시각화 + 프로젝트 설명`에 초점을 둡니다.

## Key Takeaways

- `ResNet3D-18`은 MRI 분류 실험의 안정적인 기본선으로 활용하기 좋았습니다.
- 이 프로젝트는 handcrafted feature보다 `3D volume feature learning` 자체에 초점을 두었습니다.
- score만큼이나 입력 표준화와 해석 가능성이 중요합니다.
- CAM은 모델의 예측이 실제 관심 영역과 연결되는지 검증하는 데 유용했습니다.
- 향후에는 uncertainty estimation, reproducibility 정리, config 분리가 더해지면 연구 레포로서 완성도가 높아집니다.

## Related Notes

추가 연구 요약은 [docs/research-summary.md](docs/research-summary.md)에서 볼 수 있습니다.

## One-line Summary

`ResNet3D-18`을 기본 모델로 Brain MRI 분류를 실험하고, 전처리 전략과 CAM 해석을 함께 정리한 공개용 연구 프로젝트입니다.
