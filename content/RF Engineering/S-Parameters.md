---
title: S-Parameters
tags: [rf, network-analysis]
---
# S-Parameters

## 개념

Scattering parameters는 고주파 회로의 **입사파**와 **반사·전달파** 관계를 나타냅니다. RF·Microwave 회로의 분석 및 VNA 측정에 널리 사용됩니다. 특정한 중심 주파수(예: 77 GHz)에만 적용되는 개념이 아닙니다.

2포트 네트워크의 입사파와 반사파 관계는 다음과 같습니다.

$$\begin{aligned} b_1 &= S_{11}a_1 + S_{12}a_2 \\ b_2 &= S_{21}a_1 + S_{22}a_2 \end{aligned}$$

같은 관계를 행렬로 쓰면 다음과 같습니다.

$$\begin{bmatrix} b_1 \\ b_2 \end{bmatrix} = \begin{bmatrix} S_{11} & S_{12} \\ S_{21} & S_{22} \end{bmatrix} \begin{bmatrix} a_1 \\ a_2 \end{bmatrix}$$

위의 $a_1,a_2$는 각 포트의 입사파이고 $b_1,b_2$는 나가는 파입니다.

- $S_{11}$: 입력 반사
- $S_{21}$: 정방향 전달
- $S_{12}$: 역방향 전달
- $S_{22}$: 출력 반사

## Return Loss

기준 임피던스 $Z_0$에서 부하 $Z_L$의 반사계수는

$$\Gamma=\frac{Z_L-Z_0}{Z_L+Z_0}$$

입니다. Return Loss는 $RL=-20\log_{10}|\Gamma|$ [dB]이며, $S_{11}$의 dB 값은 $20\log_{10}|S_{11}|$입니다.

> [!note]
> 매칭이 좋다고 해서 안테나 방사 효율까지 반드시 높은 것은 아닙니다.

[[Transmission Lines and PCB]] · [[Patch Antenna Basics]]
