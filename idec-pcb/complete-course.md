# PCB / RF 하드웨어 통합 학습 교재

목표: 레이다 신호처리 경험을 RF 회로, PCB, 측정 및 시스템 설계로 확장한다. 특정 주파수에 한정하지 않는다. IDEC 강의에서 출발한 독립적인 보충 교재이며 원본 슬라이드 전체의 전사나 검증된 강의 요약은 아니다.

## 목차
1. [PCB와 전자기학](#1-pcb와-전자기학)
2. [전송선로](#2-전송선로)
3. [특성 임피던스와 정합](#3-특성-임피던스와-정합)
4. [S-parameter와 측정](#4-s-parameter와-측정)
5. [접지와 전원](#5-접지와-전원)
6. [SI-PI-EMI-EMC](#6-si-pi-emi-emc)
7. [RF PCB와 MMIC](#7-rf-pcb와-mmic)
8. [설계 실습](#8-설계-실습)

## 1. PCB와 전자기학

PCB는 부품을 기계적으로 지지하고 전기적으로 연결하는 기판이다. Schematic은 연결 관계, Layout(Artwork)은 물리적 배치와 배선이다. PCBA는 부품을 실장한 PCB다.

| 용어 | 의미 |
|---|---|
| Trace | 구리 배선 |
| Pad | 부품 접속면 |
| Via | 층간 도금 연결 |
| Dielectric | 절연체, 전기장 에너지 저장 |
| Ground plane | 기준 도체와 귀환 경로 |
| Solder mask | 구리 보호 코팅 |
| Stack-up | 도체와 유전체 층의 구성 |

4층 예시 (제조사와 협의하여 결정):
~~~text
L1  Signal / RF / components
    Dielectric
L2  Continuous GND
    Core
L3  Power / slow signals
    Dielectric
L4  Signal
~~~

전압은 두 지점의 전위차, 전류는 단위 시간당 이동하는 전하량이다. 전기장 E는 전하에 힘을 가하고, 자기장 H는 전류와 시간에 따라 변하는 전기장에 관련된다. 에너지 흐름은 Poynting vector로 표현한다.

$$
\mathbf S=\mathbf E\times\mathbf H
$$

이상적인 소자의 임피던스:

$$
Z_R=R,\quad Z_L=j\omega L,\quad Z_C=\frac{1}{j\omega C}
$$

1 nH는 1 GHz에서 약 j6.28 Ω, 1 pF는 약 -j159 Ω이다. 작은 기생성분도 고주파에서 중요하다.

### Clock과 고조파

50% duty, ±A의 이상적 사각파:

$$
x(t)=\frac{4A}{\pi}\sum_{n=1,3,5,\ldots}\frac{\sin(2\pi nf_0t)}{n}
$$

100 MHz clock에는 300, 500, 700 MHz 등의 홀수 고조파가 존재한다. 실제 unipolar clock은 DC도 포함하며 duty가 다르면 짝수 고조파도 생긴다. 단일 극점 응답의 10–90% rise time은 BW ≈ 0.35/tr. 이는 절대적인 주파수 상한이 아니다.

### Faraday 법칙

$$
\Phi_B=\int_S\mathbf B\cdot d\mathbf S,\qquad V=-\frac{d\Phi_B}{dt}
$$

고정된 면적 A에 균일한 수직 자기장 B가 인가되면 V=-A dB/dt. B=B0 sin(2πft)이면 최대 유도기전력은 2πfAB0이다. 30 mm × 5 mm 루프, 10 MHz, 1 μT이면 약 9.42 mV. 간격을 0.5 mm로 줄이면 0.942 mV.

~~~text
Signal  ───────────────→
         loop area
Return  ←───────────────
~~~

신호와 귀환 경로를 가깝게 하면 자기장 결합과 방사를 줄이기 유리하다.

### MATLAB: 고조파
~~~matlab
t=linspace(0,2e-8,2000); f0=100e6;
figure; hold on
for N=[1 3 10]
    x=zeros(size(t));
    for n=1:2:2*N-1
        x=x+4/pi*sin(2*pi*n*f0*t)/n;
    end
    plot(t*1e9,x,'DisplayName',sprintf('%d terms',N))
end
grid on; legend; xlabel('Time (ns)'); ylabel('Amplitude')
~~~

복습: 100 MHz의 5차 고조파? 500 MHz. 루프 면적을 1/10로 줄이면? 동일한 균일 자기장에서 유도기전력도 1/10.

## 2. 전송선로

배선의 전달 지연을 무시할 수 없으면 전압과 전류를 위치 z와 시간 t의 함수로 다룬다. 신호 에너지는 도체 주변 전자기장을 통해 진행한다.

~~~text
Microstrip       Stripline         Grounded CPW
   S             GGGGGGGGG         G  S  G
 dielectric       dielectric       dielectric
 GGGGGGGGG           S             GGGGGGGGG
                  dielectric
                 GGGGGGGGG
~~~

Microstrip은 표면 배선, Stripline은 두 기준면 사이 배선, GCPW는 양옆과 아래에 ground가 있는 구조다. Microstrip은 공기와 유전체에 전기장이 분포하는 quasi-TEM 구조다. GCPW의 측면 ground는 적절한 via 연결이 필요하다.

### RLGC 분포정수 모델

~~~text
       R dz     L dz
  ─────/\/\/────coil────┬────
                        │
                     C dz || G dz
                        │
  ──────────────────────┴────
~~~

R [Ω/m], L [H/m], G [S/m], C [F/m]. 미소 구간에 KVL/KCL을 적용하고 dz로 나누면 전신방정식:

$$
\frac{dV}{dz}=-(R+j\omega L)I
$$
$$
\frac{dI}{dz}=-(G+j\omega C)V
$$

첫 식을 다시 미분하고 두 번째 식을 대입하면:

$$
\frac{d^2V}{dz^2}=\gamma^2 V,\quad
\gamma=\sqrt{(R+j\omega L)(G+j\omega C)}
$$

$$
V(z)=V^+e^{-\gamma z}+V^-e^{\gamma z}
$$

γ=α+jβ, α는 감쇠상수, β는 위상상수. 진행파만 대입하면:

$$
Z_0=\frac{V^+}{I^+}=\sqrt{\frac{R+j\omega L}{G+j\omega C}}
$$

무손실에서는 Z0=√(L/C), vp=1/√(LC), β=ω√(LC).

### 파장과 전기적 길이

$$
v_p\approx\frac{c}{\sqrt{\epsilon_{eff}}},\quad
\lambda_g=\frac{v_p}{f},\quad
\theta=\frac{2\pi l}{\lambda_g}
$$

유효 상대유전율 3 가정:

| f | 유도파장 | λ/10 |
|---|---:|---:|
| 100 MHz | 1731 mm | 173 mm |
| 1 GHz | 173.1 mm | 17.3 mm |
| 2.4 GHz | 72.1 mm | 7.21 mm |
| 5.8 GHz | 29.8 mm | 2.98 mm |
| 24 GHz | 7.21 mm | 0.72 mm |
| 77 GHz | 2.25 mm | 0.225 mm |

λ/10은 경험적 기준이지 절대 경계가 아니다. 디지털 신호는 전달 지연과 rise time을 비교한다. 20 mm 선로, εeff=3이면 지연 약 115.5 ps. 2.4 GHz에서 위상 약 99.8°.

복습: L이 4배이고 C가 일정하면 Z0는 2배. 주파수 10배이면 유전율 일정 조건에서 파장은 1/10.

## 3. 특성 임피던스와 정합

50 Ω은 DC 저항이 아니라 진행파 전압/전류의 비다. RF에서 50 Ω은 역사적으로 동축선의 전력 처리와 감쇠 사이의 절충 및 표준화로 널리 쓰인다. 영상용 75 Ω 등 다른 기준도 있다.

### Microstrip 폭 계산

W=배선 폭, h=기준면까지 유전체 두께, εr=상대유전율. 얇은 도체와 quasi-static 조건의 근사:

$$
\epsilon_{eff}\approx\frac{\epsilon_r+1}{2}+\frac{\epsilon_r-1}{2}(1+12h/W)^{-1/2}
$$

W/h≤1:

$$
Z_0\approx\frac{60}{\sqrt{\epsilon_{eff}}}\ln(8h/W+W/(4h))
$$

W/h≥1:

$$
Z_0\approx\frac{120\pi}{\sqrt{\epsilon_{eff}}[W/h+1.393+0.667\ln(W/h+1.444)]}
$$

폭이 커지면 일반적으로 C가 증가하고 Z0가 감소한다. h가 커지면 일반적으로 Z0가 증가한다. εr 증가 시 Z0 감소. εr=4.2, h=0.2 mm, W=0.4 mm이면 약 50 Ω. 실제 제조에는 copper 두께, solder mask, roughness, 주파수 의존성과 제조 공차를 포함한 field solver 및 제조사 stack-up이 필요하다.

### 반사

부하에서 V=V+ + V-, I=(V+ - V-)/Z0. V/I=ZL을 대입하면:

$$
\Gamma_L=\frac{V^-}{V^+}=\frac{Z_L-Z_0}{Z_L+Z_0}
$$

| ZL (Z0=50 Ω) | Γ | 의미 |
|---|---:|---|
| 50 Ω | 0 | 정합 |
| 100 Ω | 1/3 | 양의 반사 |
| 25 Ω | -1/3 | 음의 반사 |
| Open | +1 | 전압 동상 전반사 |
| Short | -1 | 전압 역상 전반사 |

실수 양의 기준 임피던스에서 반사 전력 비율은 |Γ|².

$$
RL=-20\log_{10}|\Gamma|,\quad VSWR=\frac{1+|\Gamma|}{1-|\Gamma|}
$$

100 Ω 부하의 반사 전력은 11.1%, RL=9.54 dB, VSWR=2.

### 입력 임피던스와 정합

무손실 길이 l의 선로:

$$
Z_{in}=Z_0\frac{Z_L+jZ_0\tan(\beta l)}{Z_0+jZ_L\tan(\beta l)}
$$

λ/4에서 Zin=Z0²/ZL. 50 Ω과 100 Ω을 연결할 때 70.71 Ω의 λ/4 transformer를 쓰면 설계 주파수에서 정합된다. 2.4 GHz, εeff=3 가정 시 길이 약 18 mm. 실제 폭에 따라 εeff가 달라진다.

L matching은 직렬/병렬 L,C로 특정 주파수에서 임피던스를 변환한다. 50→100 Ω의 저역통과 L-network 예시: 직렬 +j50 Ω, 부하에 병렬 -j100 Ω. 2.4 GHz에서 L≈3.32 nH, C≈0.663 pF. 기생성분과 소자 Q를 고려한다.

### Smith Chart

정규화 임피던스 z=Z/Zref를 Γ=(z-1)/(z+1)로 매핑한 원형 도표다. 중심은 정합, 오른쪽 끝은 open, 왼쪽 끝은 short, 위쪽은 유도성, 아래쪽은 용량성. 무손실 선로에서 부하에서 소스 쪽으로 이동하면 Γin=ΓL exp(-j2βl), 시계방향 회전한다.

~~~matlab
Z0=50; ZL=100; f=linspace(1e9,4e9,501);
c=299792458; vp=c/sqrt(3); f0=2.4e9;
Zt=sqrt(Z0*ZL); l=vp/(4*f0);
b=2*pi*f/vp;
Zin=Zt*(ZL+1j*Zt*tan(b*l))./(Zt+1j*ZL*tan(b*l));
g=(Zin-Z0)./(Zin+Z0);
figure; plot(f/1e9,20*log10(max(abs(g),1e-12))); grid on
xlabel('GHz'); ylabel('S11 (dB)')
figure; plot(cos(0:0.01:2*pi),sin(0:0.01:2*pi),'k'); hold on
plot(real(g),imag(g)); axis equal; grid on
xlabel('Real Gamma'); ylabel('Imag Gamma')
~~~

복습: 50 Ω 선로에 25 Ω 부하의 Γ는 -1/3. λ/4 정합은 광대역인가? 일반적으로 제한된 대역에서 유효하다.

## 4. S-parameter와 측정

고주파에서는 포트의 입사파 a와 반사/출사파 b로 네트워크를 기술한다. 실수 기준 임피던스에서 전력 정규화된 파를 사용한다.

$$
b_1=S_{11}a_1+S_{12}a_2
$$
$$
b_2=S_{21}a_1+S_{22}a_2
$$

~~~text
 a1 → ┌──────────┐ ← a2
 b1 ← │ 2-port   │ → b2
      └──────────┘
~~~

| 항목 | 의미 |
|---|---|
| S11 | 포트 1 반사 (포트 2 정합) |
| S21 | 순방향 전달 |
| S12 | 역방향 전달 |
| S22 | 포트 2 반사 (포트 1 정합) |

Sij(dB)=20log10|Sij|. 수동 선로에서 S21=-3 dB는 정합된 포트 기준 전달 전력이 약 50.1%. S11=-20 dB는 반사 전력 1%, return loss=20 dB. 삽입손실은 수동 정합 측정에서 보통 -S21(dB). 위상도 중요하며 group delay=-dφ/dω.

### VNA 실습 절차

1. 측정 주파수와 출력 레벨을 DUT 정격에 맞춘다.
2. 케이블 연결 후 SOLT 또는 적절한 TRL calibration을 수행한다.
3. 기준면이 어디인지 확인한다. PCB launch/fixture가 포함되면 필요 시 de-embedding한다.
4. S11, S21, 위상, group delay를 기록한다.
5. 케이블 움직임, 커넥터 체결, 반복 측정 편차를 확인한다.

VNA는 주파수 응답을 측정하고 TDR은 시간 영역 반사로 임피던스 불연속 위치를 추정한다. Touchstone .s2p는 복소 S-parameter 교환 형식이다.

~~~matlab
% RF Toolbox가 있을 때
% s=sparameters('dut.s2p');
% f=s.Frequencies; S=s.Parameters;
% s21=squeeze(S(2,1,:));
% plot(f/1e9,20*log10(abs(s21))); grid on
% gd=-gradient(unwrap(angle(s21)))./gradient(2*pi*f);
~~~

복습: S11=-10 dB이면 반사 전력 10%. S21=-6 dB이면 전달 전력 약 25.1%.

## 5. 접지와 전원

Ground는 이상적인 0 V 노드가 아니라 실제 임피던스를 가진 기준 도체다. 고주파 귀환 전류는 연속된 기준면에서 신호 배선 바로 아래 부근에 집중되는 경향이 있다.

~~~text
Good: signal ─────────────
      GND    ═════════════

Bad:  signal ─────────────
      GND    ═════   ═════
                    gap
~~~

Split을 가로지르는 배선은 귀환 경로를 우회시켜 loop 면적을 키울 수 있다. 신호 via로 층을 바꿀 때 동일 기준 전위의 plane 사이에 가까운 stitching via를 고려한다. 서로 다른 기준 전위는 적절한 AC 귀환 구조를 설계한다.

### PDN과 decoupling

PDN은 regulator, plane, via, capacitor, package로 이루어진 전원 공급 네트워크다. IC의 순간 전류 변화에 대응해야 한다.

$$
Z_{target}\approx\frac{\Delta V_{allow}}{\Delta I}
$$

1 V 전원에서 허용 변동 30 mV, 전류 변화 0.5 A이면 목표 임피던스 60 mΩ. 실제 주파수별 전류 스펙트럼과 regulator 안정성도 고려한다.

실제 capacitor 모델:

$$
Z_C=ESR+j\omega ESL+\frac{1}{j\omega C}
$$

$$
f_{SRF}=\frac{1}{2\pi\sqrt{ESL\,C}}
$$

100 nF, ESL=0.5 nH이면 SRF≈22.5 MHz. 그 이상에서는 유도성이 지배적이다. Bulk capacitor는 상대적으로 느린 부하 변화, local decoupling은 빠른 변화에 대응한다. 무조건 여러 용량을 병렬 연결하면 anti-resonance가 생길 수 있으므로 PDN 임피던스를 확인한다.

~~~text
Power plane ──via── IC VDD
                  │
              capacitor
                  │
GND plane ────via─┴── IC GND
~~~

Capacitor를 전원 핀 가까이 배치하고 전원/접지 연결의 루프 인덕턴스를 줄인다. 데이터시트의 권장값과 배치를 우선한다.

~~~matlab
f=logspace(3,10,1000); w=2*pi*f;
C=100e-9; ESR=0.02; ESL=0.5e-9;
Z=ESR+1j*w*ESL+1./(1j*w*C);
loglog(f,abs(Z)); grid on; xlabel('Hz'); ylabel('Ohm')
~~~

복습: decoupling의 목적은 순간 전류 공급 및 전원 변동 억제. Ground split 위 배선은 왜 문제인가? 귀환 경로 불연속.

## 6. SI-PI-EMI-EMC

SI는 신호의 전압/타이밍/파형 품질, PI는 전원 품질, EMI는 전자파 간섭, EMC는 허용 가능한 방사와 내성을 갖추는 능력이다.

### Crosstalk

인접 배선의 전기장과 자기장이 결합한다. 단순 결합 모델에서 i=Cm dv/dt, vind=M di/dt. 간격을 늘리고 평행 구간을 줄이며 기준면을 가까이 두면 일반적으로 결합이 감소한다. 3W 규칙은 경험적 기준으로 stack-up과 허용 결합에 따라 검증한다.

### Differential / Common mode

$$
V_d=V_p-V_n,\quad V_{cm}=(V_p+V_n)/2
$$

Differential pair는 두 도체의 차동 신호를 전달한다. 길이/구조 불균형은 mode conversion을 유발할 수 있다. 100 Ω differential은 각 선의 단독 50 Ω과 항상 동일하지 않으며 결합을 고려해야 한다.

### Termination

- Series: 드라이버 출력저항과 직렬저항의 합을 Z0에 맞춤. 점대점에 유용.
- Parallel: 수신단에서 Z0로 종단. 반사를 줄이지만 DC 전력 소모 가능.
- Thevenin: 두 저항으로 종단 임피던스와 bias 설정.
- AC: 직렬 RC 종단. DC 소모를 줄이나 신호 패턴 의존.

예: Z0=50 Ω, 드라이버 출력저항 15 Ω이면 series 저항의 시작값은 35 Ω. 실제 IBIS 모델과 파형으로 검증.

### EMI와 안테나

배선과 귀환 경로는 의도하지 않은 안테나처럼 동작할 수 있다. 방사는 전기적 길이, 루프 면적, 공통모드 전류, 케이블 및 구조 공진에 영향을 받는다. λ/4나 λ/2는 대표 공진 길이지만 모든 배선이 동일하게 공진하지 않는다.

### SI/PI/EMC 검증

| 문제 | 관찰 | 개선 후보 |
|---|---|---|
| 반사 | ringing, overshoot | 정합, 연속 임피던스 |
| Crosstalk | 인접 채널 잡음 | 간격, 기준면, 평행 길이 |
| 전원 노이즈 | droop, ripple | PDN, decoupling |
| EMI | 불필요한 방사 | 귀환 경로, 공통모드 억제 |
| Timing | eye closure | 손실, jitter, skew 개선 |

Eye diagram은 반복 비트 파형을 겹쳐 전압/시간 마진을 보는 도구다. TDR, oscilloscope, spectrum analyzer, near-field probe, VNA를 목적에 맞게 사용한다.

복습: rise time이 짧으면 왜 crosstalk가 커질 수 있는가? dv/dt, di/dt 증가. 차동 신호의 불균형은? 공통모드 변환 가능.

## 7. RF PCB와 MMIC

MMIC(Monolithic Microwave Integrated Circuit)는 마이크로파 회로를 하나의 반도체 칩에 집적한 것이다. PCB는 칩에 전원, 제어, RF 입출력 및 열 방출 경로를 제공한다. 패키지 핀, bond wire, bump, launch도 RF 특성에 영향을 준다.

~~~text
TX: PLL/VCO → PA → antenna
RX: antenna → LNA → mixer → IF/filter → ADC → DSP
                         ↑ LO
~~~

FMCW는 주파수 chirp를 송신하고 수신 신호와 혼합하여 beat frequency를 얻는다. 정지 표적과 이상적 선형 chirp에서 fb≈2SR/c, S는 chirp slope. 거리 분해능은 이상적으로 c/(2B). RF 회로의 손실, phase noise, leakage, channel mismatch가 실제 성능에 영향을 준다.

### RF 기본 성능

- Gain: 출력/입력 전력비. dB=10log10(Pout/Pin).
- Noise figure: 입력 SNR 대비 출력 SNR 저하.
- P1dB: 선형 이득에서 1 dB 압축되는 지점.
- IP3: 3차 상호변조의 외삽 지표.
- Isolation: 원하지 않는 경로의 결합 억제.

Friis noise factor (선형값):

$$
F_{total}=F_1+\frac{F_2-1}{G_1}+\frac{F_3-1}{G_1G_2}
$$

LNA NF=2 dB, gain=15 dB, 다음 mixer NF=10 dB이면 전체 NF≈2.72 dB. LNA 앞의 수동 손실은 수신 NF에 특히 불리하다.

### 채널 위상 오차와 MIMO

두 안테나 간격 d, broadside 기준 각도 θ에서 이상적인 위상차:

$$
\Delta\phi=\frac{2\pi d}{\lambda_0}\sin\theta
$$

배선 길이 오차 Δl에 의한 위상차 크기는 2πΔl/λg. εeff=3, 24 GHz에서 0.1 mm 차이는 약 5°. d=λ0/2이고 broadside 근처라면 5° 채널 위상 오차는 약 1.6° 각도 오차에 해당할 수 있다. 실제 배열에서는 다중 채널 보정과 알고리즘에 따라 달라진다.

~~~matlab
theta=-60:0.1:60; delta=5*pi/180;
phi=pi*sind(theta);
est=asind(max(-1,min(1,(phi+delta)/pi)));
plot(theta,est-theta); grid on
xlabel('True angle (deg)'); ylabel('Angle error (deg)')
~~~

### Layout 체크

RF 경로는 연속된 기준면, 제어 임피던스, 적절한 via transition, launch, 제조 공차를 고려한다. 전원과 디지털 노이즈가 민감한 RX에 결합하지 않도록 배치한다. 안테나 keep-out, 열 via, exposed pad는 부품 제조사 지침을 따른다. GCPW via fence 간격은 유도파장 및 모드 억제 요구에 따라 EM 해석으로 검증한다.

복습: LNA 앞 손실이 왜 중요한가? 수신 NF를 악화시킨다. MIMO 배선 길이 차이가 왜 중요한가? 채널 위상 불일치를 만든다.

## 8. 설계 실습

### 프로젝트 A: 2.4 GHz 수동 50 Ω 테스트 보드

목적: 실제 제조와 측정을 통해 선로 폭, 손실, 반사, 위상을 이해한다. 능동 RF 송신기 없이 VNA로 측정한다.

1. KiCad 등에서 두 50 Ω RF 커넥터를 연결한 schematic 작성.
2. 제조사 4층 stack-up과 유전체 정보 확보.
3. L1 RF, L2 연속 GND를 기본으로 폭을 계산하고 제조사와 협의.
4. 커넥터 footprint 및 launch는 제조사 권장 패턴 사용.
5. 직선 thru, 길이가 다른 thru, 선택적 정합 실험용 coupon을 배치.
6. RF trace에 불필요한 stub을 피하고 기준면을 유지.
7. ERC/DRC, Gerber, drill, stack-up 및 impedance 요구사항 확인.
8. 제조 후 VNA calibration 및 S11/S21 측정. 길이별 위상과 손실 비교.

설계 목표 예시: 2.4 GHz에서 S11<-15 dB, S21>-1 dB (짧은 thru, 커넥터 포함 여부 명시). 보장값이 아니라 검증할 목표다.

### 프로젝트 B: 전송선로 폭 계산 MATLAB

~~~matlab
er=4.2; h=0.2e-3;
u=linspace(0.1,8,2000);
ee=(er+1)/2+(er-1)/2./sqrt(1+12./u);
Z=zeros(size(u));
k=u<=1;
Z(k)=60./sqrt(ee(k)).*log(8./u(k)+u(k)/4);
Z(~k)=120*pi./(sqrt(ee(~k)).*(u(~k)+1.393+0.667*log(u(~k)+1.444)));
[~,i]=min(abs(Z-50));
fprintf('Approx width = %.3f mm\n',u(i)*h*1e3);
plot(u*h*1e3,Z); grid on; yline(50);
xlabel('Width (mm)'); ylabel('Z0 (Ohm)')
~~~

### 프로젝트 C: 레이다 채널 보정

두 RF 경로의 S21을 동일 기준면에서 측정한다. 기준 채널 대비 복소 비율 Hk/Href를 구하고 신뢰 가능한 대역에서 역보정 계수를 계산한다. 깊은 null에서는 역보정이 잡음을 증폭하므로 regularization 또는 대역 제한을 적용한다. 보정 전후 진폭/위상 오차와 각도 추정 오차를 비교한다.

### 학습 완료 체크리스트

- [ ] PCB 단면과 귀환 경로를 직접 그릴 수 있다.
- [ ] RLGC에서 Z0를 유도할 수 있다.
- [ ] 주파수별 파장과 전기적 길이를 계산한다.
- [ ] 반사계수, VSWR, return loss를 변환한다.
- [ ] Smith Chart의 기본 위치와 회전을 이해한다.
- [ ] S11/S21의 크기와 위상을 해석한다.
- [ ] PDN 목표 임피던스와 capacitor SRF를 계산한다.
- [ ] SI/PI/EMI 문제를 구분하고 개선 후보를 설명한다.
- [ ] RF PCB stack-up 및 제조 제약을 설명한다.
- [ ] VNA 측정과 채널 보정 계획을 세운다.

## 참고 자료

- [IDEC PCB 강의 목록](https://www.idec.or.kr/vod/apply/list/?pay=&search_val=pcb)
- David M. Pozar, Microwave Engineering.
- Howard Johnson and Martin Graham, High-Speed Digital Design.
- Eric Bogatin, Signal and Power Integrity — Simplified.
- Mark I. Montrose, Printed Circuit Board Design Techniques for EMC Compliance.
- [KiCad 공식 문서](https://docs.kicad.org/)

위 책은 추가 학습 권장 자료이며 본 문서를 작성하며 해당 판본을 직접 대조한 것은 아니다. MATLAB 코드는 교육용 예제로 실제 실행 및 제조 검증을 하지 않았다. 수식은 GitHub Markdown용 LaTeX, 그림은 텍스트 개념도다.
