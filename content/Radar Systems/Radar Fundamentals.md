---
title: Radar Fundamentals
tags: [radar, fundamentals]
---
# Radar Fundamentals

레이더는 전자기파를 송신하고 표적에서 산란된 신호를 수신하여 **거리(range), 방사 방향 속도(radial velocity), 방향(angle)**을 추정하는 능동 센서입니다.

## 거리 및 속도

모노스태틱 레이더에서 표적까지 거리가 $R$일 때 왕복 지연은

$$
\tau = \frac{2R}{c}
$$

입니다. 도플러 주파수의 크기는

$$
|f_D| = \frac{2|v_r|}{\lambda}
$$

입니다. 부호는 좌표계와 신호 정의에 따라 달라집니다.

## 시스템 관점

- Waveform: 대역폭, 관측 시간, chirp 기울기
- RF chain: 잡음지수, 위상잡음, 송수신 격리
- Antenna: 이득, 빔폭, 편파, 배열 간격
- Processing: FFT, beamforming, CFAR, tracking

## 함께 공부할 문서

[[FMCW Radar Basics]] · [[Frequency Scaling Examples]] · [[MIMO AoA Fundamentals]] · [[77 GHz Radar Bands]]

## 이해도 확인

1. 거리 분해능과 최대 탐지 거리는 왜 서로 다른가?
2. RF 하드웨어의 위상 오차는 AoA 추정에 어떤 영향을 주는가?
