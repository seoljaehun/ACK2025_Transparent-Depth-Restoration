# A Depth Restoration Algorithm of Transparent Objects for Humanoid Robots

**휴머노이드 로봇을 위한 투명 물체 깊이 복원 알고리즘**

ACK 2025 학술발표대회 · 논문집 32권 2호, pp. 384–387  
설재훈, 강소정, 노예진, 이규원, 김경민, 류병석, 김영균

[Paper](https://koreascience.kr/article/CFKO202532439676468.pub)

## Overview

단일 RGB 이미지로부터 추정한 깊이 맵의 투명 물체 영역을 복원하는 연구이다. 투명 물체는 빛의 굴절과 투과로 인해 표면의 색상 및 질감 정보가 불분명하므로, 기존 단안 깊이 추정(Monocular Depth Estimation, MDE) 모델에서 실제 물체의 형상과 다른 깊이가 예측되는 문제가 발생한다.

본 연구에서는 초기 깊이 맵과 보조 시각 정보를 활용하는 U-Net 기반 **Residual Depth Restoration** 모델을 제안한다. 물체의 경계와 표면 법선 정보를 Attention Block에 통합하고, 투명 영역의 깊이 오차를 집중적으로 학습하여 기하학적 정보를 개선한다.

정확한 물체 깊이 정보가 필요한 로봇의 파지점 추정, 충돌 회피 및 조작 계획에 활용하는 것을 목표로 한다.

## Problem Statement

대표적인 MDE 모델인 MiDaS(DPT-Large, 384)를 활용하여 불투명 물체와 투명 물체의 깊이 추정 결과를 비교하였다.

<p align="center">
  <a href="Image_Data/mde-comparison.png"><img src="Image_Data/mde-comparison.png" width="640" alt="MiDaS depth estimation for opaque and transparent objects"></a><br>
  <sub>Monocular depth estimation comparison: opaque vs. transparent objects</sub>
</p>

불투명 물체는 전반적인 외곽과 깊이 구조가 비교적 잘 나타나지만, 투명 물체는 배경을 투과하는 빛과 굴절 때문에 내부 및 경계 깊이가 부정확하게 추정되는 모습을 보인다.

<div align="center">

| Object | RMSE ↓ | MAE ↓ | REL ↓ | δ 1.05 ↑ (%) | δ 1.10 ↑ (%) | δ 1.15 ↑ (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Opaque | **0.0247** | **0.0170** | **0.0320** | **83.04** | **93.38** | **96.70** |
| Transparent | 0.0434 | 0.0368 | 0.0717 | 44.41 | 75.79 | 89.39 |

</div>

투명 물체의 RMSE와 MAE가 증가하고 모든 δ 정확도 지표가 저하되었다. 이러한 결과를 바탕으로, 초기 깊이 맵에서 손실된 형상 정보를 보완할 수 있는 경계 및 표면 법선 정보를 깊이 복원 과정에 도입하였다.

<sub>기존 프로젝트의 문제 분석 실험으로, 아래 논문 본 실험의 Baseline 수치와는 별도로 제시한다.</sub>

## Method

### System Architecture

<p align="center">
  <a href="Image_Data/system-architecture.png"><img src="Image_Data/system-architecture.png" width="760" alt="Overall transparent object depth restoration architecture"></a><br>
  <sub>Overall system architecture</sub>
</p>

전체 시스템은 세 단계로 구성된다.

- **MDE Depth Estimation**: RGB 이미지로부터 MiDaS를 이용하여 초기 깊이 맵을 생성한다.
- **Auxiliary Visual Cue Extraction**: 동일한 RGB 이미지에서 독립적인 모델을 통해 Occlusion Edge, Contact Edge, Surface Normal 및 Segmentation Mask를 추출한다.
- **Depth Restoration**: RGB 이미지와 초기 깊이 맵을 입력받아 깊이 오차를 추정하며, 보조 시각 정보와 투명 물체 영역 마스크를 이용하여 최종 깊이를 복원한다.

### Auxiliary Visual Cues

<p align="center">
  <a href="Image_Data/auxiliary-visual-cues.png"><img src="Image_Data/auxiliary-visual-cues.png" width="640" alt="RGB input, predicted auxiliary cues and ground-truth edge, mask and normal"></a><br>
  <sub>Auxiliary visual cue prediction and ground truth</sub>
</p>

투명 물체의 형상을 표현하는 네 가지 보조 시각 정보를 독립적인 딥러닝 모델로 추출한다.

| Visual Cue | Model | Role |
| :--- | :--- | :--- |
| Occlusion Edge | U-Net | 물체와 배경 사이의 깊이 불연속성 |
| Contact Edge | U-Net | 물체와 다른 표면이 맞닿는 경계 및 접촉부의 깊이 연속성 |
| Surface Normal | DeepLabV3+ | 표면 방향과 기하학적 구조 |
| Segmentation Mask | U-Net++ | 투명 물체 영역의 분리 및 복원 대상 지정 |

### Residual Depth Restoration

<p align="center">
  <a href="Image_Data/residual-restoration-model.png"><img src="Image_Data/residual-restoration-model.png" width="760" alt="U-Net residual depth restoration architecture with attention blocks"></a><br>
  <sub>U-Net-based residual estimation with multi-stage attention</sub>
</p>

복원 모델은 U-Net 기반 Encoder-Decoder 구조를 사용한다. RGB 이미지(3채널)와 정규화된 초기 깊이 맵(1채널)을 결합한 4채널 입력으로부터 1채널 Residual Depth Map을 예측한다. Encoder에서 추출한 다중 해상도 특징은 Skip Connection을 통해 Decoder에 전달한다.

초기 깊이 맵에 대한 오차만 학습하여 기존 깊이 구조를 보완한다.

$$
D_{\mathrm{restored}} = D_{\mathrm{init}} + \hat{R}
$$

**Attention Block**

보조 시각 정보의 특성에 따라 서로 다른 Encoder 단계에서 Attention을 적용한다.

<div align="center">

| Visual Cue | Feature Channels | Application |
| :--- | :---: | :--- |
| Occlusion Edge | 64 | 고해상도 물체 외곽 정보 |
| Contact Edge | 256 | 물체와 표면의 접촉 구조 |
| Surface Normal | 512 | 저해상도 표면 방향 및 전체 형상 |

</div>

보조 입력을 3×3 Conv, Batch Normalization, ReLU로 인코딩하고, 주 네트워크 특징 맵과 동일한 공간 해상도 및 채널 크기로 변환한다. 두 특징을 합산한 후 Conv와 Sigmoid를 거쳐 위치·채널별 가중치를 산출하고, 원래 특징 맵에 곱한다.

$$
A = \sigma\left(\mathrm{Conv}_{3\times3}(F + F_{\mathrm{aux}})\right)
$$

$$
F_{\mathrm{att}} = F \odot A
$$

### Depth Normalization & Scale-Shift Alignment

MDE 모델의 출력 스케일 차이를 줄이기 위해 초기 깊이를 Min-Max 정규화하여 [0, 1] 범위의 상대 깊이 표현으로 변환한다. 이후 미터 단위 GT 깊이를 초기 깊이의 스케일에 맞추도록 최소제곱 기반 Scale-Shift 정렬을 수행한다.

$$
D_{\mathrm{gt,aligned}} = sD_{\mathrm{gt}} + t
$$

$$
R_{\mathrm{gt}} = D_{\mathrm{gt,aligned}} - D_{\mathrm{init}}
$$

이렇게 정의된 Residual Depth를 정답 레이블로 사용한다. 공개 전처리 코드에서는 입력 및 보조 맵을 512×288 해상도로 구성하며, 정렬 함수에 영역 마스크를 함께 전달한다.

### Loss Function

정확한 깊이 값뿐 아니라 경계와 표면의 기하학적 일관성을 유지하기 위해 다음 세 가지 손실을 사용한다.

- **L1 Loss**: 예측 Residual과 GT Residual 간의 절대 오차 최소화
- **Gradient Consistency Loss**: 복원 깊이와 정렬된 GT 깊이 사이의 수평·수직 기울기 차이 최소화
- **Surface Normal Consistency Loss**: 복원 깊이와 GT 깊이에서 유도한 표면 법선의 방향 유사도 향상

$$
\mathcal{L} =
\mathcal{L}_{\mathrm{L1}}^{M} +
\mathcal{L}_{\mathrm{grad}}^{M} +
0.01\mathcal{L}_{\mathrm{normal}}^{M}
$$

여기서 $M$은 투명 물체 영역의 Segmentation Mask이며, 각 손실을 투명 영역에 집중시키는 데 사용한다. 공개 손실 코드에서는 마스킹된 오차를 유효 픽셀 수로 정규화하고, 깊이 기울기로부터 Sobel 기반 법선 벡터를 계산한다. 추론 코드 또한 예측 Residual에 마스크를 적용한 후 초기 깊이와 합산한다.

## Experiments

### Dataset

[ClearGrasp Dataset](https://sites.google.com/view/cleargrasp/data)을 사용하여 모델을 학습하고 평가하였다. 데이터셋은 RGB 이미지, Ground-truth Depth, Edge Map, Surface Normal, Segmentation Mask로 구성된다.

<div align="center">

| Train | Validation | Test |
| :---: | :---: | :---: |
| 45,454 | 705 | 521 |

</div>

### Evaluation Protocol

복원 성능은 ClearGrasp 테스트셋의 투명 물체 영역에서 RMSE, MAE, REL 및 δ 정확도 지표를 기준으로 평가하였다.

- **RMSE**: 오차 제곱 평균의 제곱근
- **MAE**: 평균 절대 오차
- **REL**: 평균 절대 상대 오차
- **δ Accuracy**: 깊이 예측과 정답의 비율이 지정된 오차 기준(1.05, 1.10, 1.15)을 만족하는 픽셀 비율

비교 실험은 초기 MDE 깊이, RGB로부터 직접 깊이를 예측하는 U-Net, Residual 학습 방식의 U-Net, Attention Block을 적용한 최종 제안 모델로 구성한다.

## Results

### Auxiliary Visual Cue Estimation

<div align="center">

| Visual Cue | Metric | Result |
| :--- | :--- | :---: |
| Occlusion Edge | Classification Accuracy | 88% |
| Contact Edge | Classification Accuracy | 72% |
| Segmentation Mask | Pixel Accuracy | 98.21% |
| Surface Normal | Mean Angular Error | 4.89° |

</div>

논문에서 보고한 보조 시각 정보의 추출 성능으로, 물체 경계와 표면 방향 정보를 깊이 복원에 활용할 수 있음을 확인하였다.

### Qualitative Results

<p align="center">
  <a href="Image_Data/depth-restoration-results.png"><img src="Image_Data/depth-restoration-results.png" width="640" alt="Initial depth, restored depth and ground-truth depth comparison"></a><br>
  <sub>Initial depth · Restored depth · Ground truth</sub>
</p>

초기 깊이 맵에서 불분명했던 투명 물체의 내부와 경계가 복원된 깊이 맵에서 보다 뚜렷하게 나타난다. 특히 표면 굴곡과 외곽 구조의 표현이 GT 깊이에 가까워졌다.

### Quantitative Results & Ablation Study

<div align="center">

| Method | RMSE ↓ | MAE ↓ | REL ↓ | δ 1.05 ↑ (%) | δ 1.10 ↑ (%) | δ 1.15 ↑ (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| MDE (MiDaS) | 0.0968 | 0.0850 | 0.2032 | 22.47 | 40.37 | 53.78 |
| U-Net (Depth) | 0.0411 | 0.0346 | 0.0674 | 48.70 | 76.93 | 89.13 |
| U-Net (Res) | 0.0386 | 0.0326 | 0.0668 | 51.10 | 75.97 | 88.20 |
| **U-Net + Attn (Ours)** | **0.0196** | **0.0154** | **0.0346** | **78.71** | **93.50** | **97.13** |

</div>

논문 표 1의 실험 결과, 최종 제안 모델은 모든 평가지표에서 비교 모델보다 우수한 성능을 보였다.

- **Residual Learning**: 직접 깊이를 추정하는 U-Net(Depth) 대비 U-Net(Res)의 RMSE, MAE, REL이 감소하였다.
- **Attention Block**: Residual 모델에 Attention을 적용했을 때 RMSE, MAE, REL이 각각 약 1.97배, 2.12배, 1.93배 낮아졌다.
- **Overall Improvement**: MDE Baseline 대비 RMSE는 0.0968에서 0.0196으로, MAE는 0.0850에서 0.0154로 감소하였다. 각각 약 4.94배, 5.52배 낮은 오차를 달성하였다.

### Discussion

실험 결과, 초기 깊이에 대한 Residual 학습과 경계·표면 법선 기반 Attention을 결합하는 방식이 투명 물체 영역의 깊이 복원 성능을 개선함을 확인하였다. 복원된 깊이 정보는 향후 로봇의 물체 표면 인식, 파지점 추정 및 장애물 회피 계획에 활용할 수 있다.

## Repository Structure

```text
ACK2025_Transparent-Depth-Restoration/
├── Depth_Correction_설재훈/
│   ├── MiDaS/                  # 초기 깊이 추정 모델
│   ├── Deeplab_Normal/          # 표면 법선 추정 모델
│   ├── U-Net_Depth/             # 직접 깊이 추정 비교 모델
│   ├── U-Net_Residual/          # Residual 학습 비교 모델
│   └── U-Net_Attention/         # 제안 깊이 복원 모델
├── Edge_Detection/              # 경계 검출 실험 노트북
├── Normal/                      # 표면 법선 추정 관련 코드
├── Segmentation/                # 객체 분할 모델 및 비교 실험
├── Image_Data/                  # 네트워크 구조 및 실험 결과 이미지
├── Reference/                   # 참고 문헌
└── README.md
```

제안 모델의 주요 구현은 [U-Net_Attention](Depth_Correction_설재훈/U-Net_Attention/)에 포함되어 있다.

- [Unet_attention.py](Depth_Correction_설재훈/U-Net_Attention/model/Unet_attention.py): U-Net 구조 및 다단계 Attention Block
- [dataset_image.py](Depth_Correction_설재훈/U-Net_Attention/dataset/dataset_image.py): 데이터 전처리, 초기 깊이 정규화 및 Residual 레이블 생성
- [loss1_basic.py](Depth_Correction_설재훈/U-Net_Attention/loss/loss1_basic.py): 마스크 기반 손실 함수
- [inference.py](Depth_Correction_설재훈/U-Net_Attention/inference.py): 보조 맵을 입력받아 Residual 및 복원 깊이 결과 생성

## Publication & Citation

**Jaehoon Seol**, Sojeong Kang, Yejin Noh, Gyuwon Lee, Gyeongmin Kim, Byeongseok Ryu, Younggyun Kim. *A Depth Restoration Algorithm of Transparent Objects for Humanoid Robots.* ACK 2025 학술발표대회 논문집, 32(2), 384–387, 2025. [Paper](https://koreascience.kr/article/CFKO202532439676468.pub)

```bibtex
@inproceedings{seol2025transparent,
  title     = {A Depth Restoration Algorithm of Transparent Objects for Humanoid Robots},
  author    = {Seol, Jaehoon and Kang, Sojeong and Noh, Yejin and Lee, Gyuwon and Kim, Gyeongmin and Ryu, Byeongseok and Kim, Younggyun},
  booktitle = {ACK 2025 학술발표대회 논문집},
  volume    = {32},
  number    = {2},
  pages     = {384--387},
  year      = {2025},
  url       = {https://koreascience.kr/article/CFKO202532439676468.pub}
}
```

## References

- [Full reference list](Reference/reference)
