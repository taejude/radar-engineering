# IDEC PCB 설계 학습 노트

**[전체 통합 학습 교재 (8단계)](complete-course.md)** — PCB 기초부터 RF/MMIC, MATLAB, 설계 및 측정 실습까지. 아래는 기존 학습 기록이다.

참고 강의: [SoC 검증을 위한 PCB 설계 - 2019](https://www.idec.or.kr/vod/apply/view/?no=175)

이 문서는 강의 원본이 아니라 학습 대화에서 정리한 요약 및 보충 설명이다.

## 학습 로드맵

- [x] PCB 기본 개념
- [ ] 전자기학 기초: 고조파, Faraday 법칙
- [ ] EMI / EMC
- [ ] Ground, Return Current, Image Plane
- [ ] Bypass, Decoupling, Bulk Capacitor
- [ ] Microstrip, Stripline, Differential Pair
- [ ] 임피던스 정합 및 반사
- [ ] Trace Routing, Via
- [ ] Crosstalk
- [ ] Termination
- [ ] 실제 설계 사례

## Chapter 1. PCB 기본 개념

PCB(Printed Circuit Board)는 부품을 실장하고 전기적으로 연결하는 기판이다. 부품 실장 전에는 Bare PCB, 실장 후에는 PCBA라고 한다.

| 구성 요소 | 역할 |
|---|---|
| Copper | 도체층 |
| Dielectric | 도체층 사이 절연체 |
| Trace | 신호 배선 |
| Via | 서로 다른 층의 전기적 연결 |
| Pad | 부품 접속 및 납땜 |
| Solder Mask | 구리 배선 보호 |
| Ground Plane | 기준 전압 및 귀환 전류 경로 |

### PCB 단면 개념도

```text
        IC
      ┌──────┐
      └─┬──┬─┘
        Pad
 ─────── Copper trace ───────
         Dielectric       │ Via
 ═══════ Ground plane ════╧══
```

### Schematic과 Artwork

Schematic은 부품의 전기적 연결 관계를 정의한다. Artwork는 실제 기판의 부품 배치와 배선을 결정한다. 고속 PCB에서는 단순 연결뿐 아니라 신호 무결성 및 전자파 특성을 고려해야 한다.

### 보충 이론: 실제 배선의 RLGC 모델

배선은 이상적인 도선이 아니다. 단위 길이당 R(직렬 저항), L(직렬 인덕턴스), G(병렬 컨덕턴스), C(병렬 커패시턴스)로 모델링할 수 있다.

```text
Signal ── R ── L ──┬─────
                   │
                 C ∥ G
                   │
Reference ─────────┴─────
```

- R: 도체 손실
- L: 자기장 에너지 저장
- C: 전기장 에너지 저장
- G: 유전체 손실 및 누설

인덕터와 커패시터의 이상적인 임피던스:

$$
Z_L=j2\pi fL
$$

$$
Z_C=\frac{1}{j2\pi fC}
$$

주파수가 증가하면 유도성 리액턴스의 크기는 증가하고 용량성 리액턴스의 크기는 감소한다.

| 주파수 | 1 nH의 리액턴스 크기 | 1 pF의 리액턴스 크기 |
|---|---:|---:|
| 1 MHz | 0.00628 Ω | 159155 Ω |
| 100 MHz | 0.628 Ω | 1591.55 Ω |
| 1 GHz | 6.28 Ω | 159.15 Ω |
| 10 GHz | 62.83 Ω | 15.92 Ω |

이상 소자 계산이며 실제 소자의 자기공진 및 기생성분은 고려하지 않는다.

### MATLAB 실습

```matlab
f = logspace(6,11,501);
L = 1e-9;
C = 1e-12;
XL = 2*pi*f*L;
XC = 1./(2*pi*f*C);
loglog(f,XL,f,XC);
grid on;
xlabel('Frequency (Hz)');
ylabel('Reactance magnitude (Ohm)');
legend('Inductor','Capacitor');
```

### RF 및 레이다 응용

PCB의 배선 구조와 유전체는 신호의 감쇠, 전달 지연, 위상에 영향을 준다. MIMO 레이다에서는 수신 채널별 진폭 및 위상 불일치가 각도 추정 오차의 원인이 될 수 있다. 특정 주파수에 한정하지 않고 이러한 원리를 공부한다.

### 복습

1. Dielectric의 역할은? — 구리층 사이 절연.
2. 주파수가 증가하면 이상적인 인덕터의 리액턴스는? — 증가.
3. 고주파 PCB 설계에서 고려할 것은? — 배선의 전기적·전자기적 특성.

학습 대화 복습 결과: 3/3 정답.

## 다음 학습

Clock의 주파수 특성, 고조파, Faraday 법칙. 강의 원본 PPT는 공개 저장소에 업로드하지 않는다.
