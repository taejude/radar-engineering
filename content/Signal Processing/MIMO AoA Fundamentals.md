---
title: MIMO AoA Fundamentals
tags: [radar, mimo, aoa]
---
# MIMO AoA Fundamentals

## 목표

다중 채널의 위상 차이를 활용해 **Angle of Arrival (AoA)**을 추정합니다. FMCW MIMO에서는 송신·수신 소자의 조합으로 **가상 배열(virtual array)**을 형성할 수 있습니다.

## ULA Plane-Wave Model

배열 broadside 기준 각도 $\theta$와 소자 간격 $d$를 가정하면 인접 소자 위상차의 크기는

$$
|\Delta\phi|=\frac{2\pi d}{\lambda}|\sin\theta|
$$

입니다. 위상 부호는 좌표계에 따라 달라집니다.

## 비교 알고리즘

- Conventional beamforming
- MUSIC / ESPRIT
- Deterministic Maximum Likelihood (DML)
- Sparse recovery (OMP 등)

## 현실적인 오차 요인

- 채널 간 위상·진폭 불일치
- 소자 위치 오차 및 Mutual Coupling
- 저 SNR과 근접한 다중 표적
- TDM-MIMO에서 이동 표적의 추가 위상

**성능 지표:** Angle RMSE, target separation success rate, runtime

[[FMCW Radar Basics]] · [[Patch Antenna Basics]]
