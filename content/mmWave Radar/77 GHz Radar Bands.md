---
title: 77 GHz Radar Bands
tags: [mmwave, rf, fmcw]
---
# 77 GHz Radar Bands

## Carrier Frequency vs. Bandwidth

차량용 레이더에서는 **76–77 GHz** 및 **77–81 GHz** 등의 구분을 접할 수 있습니다. 정확한 사용 가능 주파수와 전력 규정은 국가별 전파 규정 및 장비 인증에 따라 별도로 확인해야 합니다.

- $f_c$: 중심 주파수. 파장·배열 간격·안테나 크기 등에 영향
- $B$: 실제 chirp가 스윕하는 폭. 이상적인 거리 분해능에 영향
- $T_c$: chirp 시간. 기울기 $S=B/T_c$에 영향

## 계산 예시

$77\,\mathrm{GHz}$에서 자유공간 파장:

$$
\lambda_0=\frac{c}{f_c}\approx 3.89\,\mathrm{mm}
$$

$4\,\mathrm{GHz}$ 대역폭의 거리 분해능:

$$
\Delta R=\frac{c}{2B}\approx 3.75\,\mathrm{cm}
$$

## 설계 관점

- PCB 유전체, 표면 거칠기, via 및 transition의 영향 검토
- 안테나 $S_{11}$, efficiency, 패턴의 주파수 응답 확인
- MIMO 배열의 채널 위상과 소자 간격 관리

[[FMCW Radar Basics]] · [[Transmission Lines and PCB]] · [[Patch Antenna Basics]]
