# Research Summary

## Overview

이 프로젝트는 학부연구생 기간 중 수행한 Brain MRI 연구를 공개 가능한 범위로 다시 정리한 문서입니다.  
핵심은 `ResNet3D-18`을 기준선으로 두고, 입력 feature representation, 분류 구조, 해석 가능성까지 함께 살핀 점입니다.

## Main Research Questions

1. Brain MRI에서 `ResNet3D-18`이 안정적인 3D baseline이 될 수 있는가
2. 입력 정렬과 전처리가 3D feature 학습 안정성에 어떤 영향을 주는가
3. `CAM`으로 모델의 판단 근거를 시각적으로 확인할 수 있는가

## Experiment Components

- 2-class classification
- 3-class classification
- DenseNet comparison
- CAM visualization
- 3D feature learning workflow documentation

## Publicly Shared Outputs

- CAM example image
- CAM preview GIF
- CAM output video
- README-based research narrative

## Not Included

아래 항목은 공개 저장소에 포함하지 않았습니다.

- metadata CSV
- raw MRI data
- internal file paths and environment-specific settings
- private lab management artifacts

## Why The Baseline Matters

`ResNet3D-18`은 지나치게 복잡하지 않으면서도 volumetric feature를 직접 다룰 수 있어, MRI 연구의 실험 기준점으로 적절했습니다.  
이후 3-class 분류나 DenseNet 비교도 이 baseline을 중심으로 확장할 수 있었습니다.

## Final Message

이 프로젝트는 "의료영상 모델 성능"만 보여주는 것이 아니라,  
`입력 표준화 -> 3D feature learning -> 분류 -> 해석 가능성 검토`까지 하나의 연구 흐름으로 정리했다는 데 의미가 있습니다.
