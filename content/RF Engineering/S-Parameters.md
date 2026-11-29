---
title: S-Parameters
tags: [rf, network-analysis]
---
# S-Parameters

## 개념

Scattering parameters는 고주파 회로의 **입사파**와 **반사·전달파** 관계를 나타냅니다. 마이크로파 회로의 분석 및 VNA 측정에 널리 사용됩니다.

2포트 회로는

$$
\begin{bmatrix}b_1\\b_2\end{bmatrix}
=
\begin{bmatrix}S_{11}&S_{12}\\S_{21}&S_{22}\end{bmatrix}
\begin{bmatrix}a_1\\a_2\end{bmatrix}
$$

로 표현합니다.

- $S_{11}$: 입력 반사
- $S_{21}$: 정방향 전달
- $S_{12}$: 역방향 전달
- $S_{22}$: 출력 반사

## Return Loss

기준 임피던스 $Z_0$에서 부하 $Z_L$의 반사계수는

$$
\Gamma=\frac{Z_L-Z_0}{Z_L+Z_0}
$$

입니다. Return Loss는 $RL=-20\log_{10}|\Gamma|$ [dB]이며, $S_{11}$의 dB 값은 $20\log_{10}|S_{11}|$입니다.

> [!note]
> 매칭이 좋다고 해서 안테나 방사 효율까지 반드시 높은 것은 아닙니다.

[[Transmission Lines and PCB]] · [[Patch Antenna Basics]]
