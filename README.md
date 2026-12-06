# **Circular / Racetrack Ring Resonator의 분석 및 Critical Coupling 설계**

# **1. 개요**
이전에는 gdsfactory와 Meep을 사용하여 Circular Ring Resonator와 Racetrack Ring Resonator의 Transmission Spectrum을 분석하였습니다. 당시 원형 Ring에서 공진 dip이 굉장히 얕게 나타났고, Racetrack으로 구조를 변경하였을 때 dip의 깊이가 증가하는 것을 확인하였습니다.

그런데 coupling length가 증가하면 정말 무조건 Extinction Ratio가 증가하는 것일까요? 이번에는 이 부분을 다시 확인하기 위해 단순히 FDTD를 반복하는 것이 아닌, Local Mode Solver를 통해 물리적 파라미터를 추출하고 PhotonForge의 Compact Model에 적용하는 방식으로 분석을 진행하였습니다.

기존 Meep 연구는 [README_Meep.md](./README_Meep.md)에 보존하였습니다. 이번 연구에서는 3D FDTD를 새로 실행하지 않았으며 Tidy3D Cloud Credit을 사용하지 않았습니다.

## **1-1. 구조 및 스펙**

| 항목 | Circular | Racetrack |
|---|---:|---:|
| Ring radius (중심선) | 5.0 μm | 5.0 μm |
| Bus–Ring gap (초기) | 0.2 μm | 0.2 μm |
| Straight coupling length | 0 μm | 3.0 μm |
| Waveguide width | 0.4 μm | 0.4 μm |
| Si thickness | 0.22 μm | 0.22 μm |
| Ring length | 31.4159 μm | 37.4159 μm |
| Reference wavelength | 1.55 μm | 1.55 μm |

Core는 Si(n = 3.47), Cladding은 SiO₂(n = 1.444)로 설정하였습니다. 재료 굴절률은 상수로 가정하였고, 기본 분석에서 전파 손실은 2 dB/cm로 설정하였습니다. 분석 환경은 Python, Jupyter Notebook, PhotonForge 2.2.0 및 Tidy3D Local Mode Solver입니다.

기존 구조의 Layout은 다음과 같습니다.

![Circular layout](./layout.png)

![Racetrack layout](./racetrack_layout.png)

# **2. Ring Resonator의 수학적 모델링**

Single-bus All-pass Ring Resonator의 Through port 전달함수는 다음과 같습니다.

$$
T=\left|\frac{r-ae^{-j\phi}}{1-rae^{-j\phi}}\right|^2
=\frac{a^2+r^2-2ar\cos\phi}{1+a^2r^2-2ar\cos\phi}
$$

여기서 $r$은 self-coupling coefficient, $\kappa$는 field coupling coefficient, $a$는 Ring 한 바퀴의 amplitude transmission입니다.

$$
r=\sqrt{1-\kappa^2},\qquad
a=10^{-\alpha_{\mathrm{dB}}L/20},\qquad
\phi=\frac{2\pi n_{\mathrm{eff}}L}{\lambda}
$$

$\alpha_{\mathrm{dB}}$의 단위는 dB/μm이며 $L$은 μm입니다. 결합부 자체의 추가 손실과 위상은 위의 이상적인 모델에서 제외하였습니다.

공진 조건인 $\phi=2m\pi$를 대입하면

$$
T_{\mathrm{res}}=\left(\frac{r-a}{1-ra}\right)^2
$$

가 됩니다. 즉, coupling이 강할수록 dip이 무조건 깊어지는 것이 아니라 $r=a$일 때 Through port에서 완전한 상쇄가 이루어집니다. 이것이 Critical coupling입니다.

$$
\kappa_c=\sqrt{1-a^2}
$$

반경 5 μm, 전파 손실 2 dB/cm인 Circular Ring의 경우 $a=0.999277$, $\kappa_c=0.038023$으로 계산됩니다.

## **2-1. Under / Critical / Over Coupling**

PhotonForge의 RingModel을 사용하여 위의 세 가지 결합 조건을 비교하였습니다. 이 단계에서는 $n_{\mathrm{eff}}=2.4$, $n_g=4.244$를 초기 가정값으로 사용하였습니다.

| Coupling regime | Field κ | FWHM (pm) | Loaded Q | ER (dB) |
|---|---:|---:|---:|---:|
| Undercoupled | 0.019011 | 5.173 | 298,369 | 4.433 |
| Critical coupling | 0.038023 | 8.240 | 187,323 | 40.642 |
| Overcoupled | 0.100000 | 32.705 | 47,198 | 2.518 |

처음에는 Q factor가 약 30만까지 나오는 것을 보고 모델에 문제가 있는 것이 아닌가 생각하였습니다. 하지만 전파 손실을 2 dB/cm로 설정한 경우 Ring 한 바퀴의 손실이 약 0.00628 dB밖에 되지 않기 때문에, 이상적인 모델에서는 충분히 설명 가능한 값입니다.

또한 Overcoupling에서는 coupling이 증가하였음에도 ER이 감소하고 FWHM은 증가하는 것을 확인하였습니다. 따라서 Q factor 혹은 dip의 깊이만 보고 Under/Overcoupling을 판단하는 것은 어렵습니다.

![Under / Critical / Over Coupling](./figures/Circular_MRR_Coupling_Comparison.png)

## **2-2. Lorentzian Line Shape와 Q factor**

왜 Ring Resonator의 공진을 Lorentzian 함수로 fitting할 수 있는지 알아보겠습니다.

단일 공진 모드의 복소 전기장이 시간에 따라 다음과 같이 감쇠한다고 가정합니다.

$$
E(t)=E_0e^{-\gamma t}e^{j\omega_0t},\qquad t\geq0
$$

이를 Laplace Transform하면

$$
E(s)=\frac{E_0}{s+\gamma-j\omega_0}
$$

가 됩니다. 수렴 영역에 허수축이 포함되므로 $s=j\omega$를 대입하여 Fourier Transform을 구할 수 있습니다.

$$
E(\omega)=\frac{E_0}{\gamma+j(\omega-\omega_0)}
$$

Power Spectrum은 복소 전기장의 절댓값 제곱에 비례하므로

$$
|E(\omega)|^2=\frac{|E_0|^2}{\gamma^2+(\omega-\omega_0)^2}
$$

라는 Lorentzian 형태가 도출됩니다. Half maximum 조건을 대입하면 $\Delta\omega_{\mathrm{FWHM}}=2\gamma$이며, Energy는 $e^{-2\gamma t}$로 감쇠하므로

$$
Q=\frac{\omega_0}{2\gamma}
=\frac{\omega_0}{\Delta\omega}
\approx\frac{\lambda_0}{\Delta\lambda}
$$

가 됩니다. 마지막 식은 좁은 선폭에서의 파장 영역 근사식입니다.

Single-bus Ring의 경우에는 직접 통과하는 빛과 Ring에서 다시 결합된 빛의 간섭을 고려하여, 고립된 공진 근처에서 다음과 같은 Lorentzian dip을 얻을 수 있습니다.

$$
T(\omega)=1-\frac{4\gamma_i\gamma_c}
{(\omega-\omega_0)^2+(\gamma_i+\gamma_c)^2}
$$

여기서 $\gamma_i$, $\gamma_c$는 각각 내부 손실과 결합에 의한 amplitude decay rate입니다. 즉 Lorentzian fitting은 단순히 그래프의 모양이 비슷하기 때문에 사용하는 것이 아니라 공진기의 시간 영역 감쇠로부터 도출되는 것입니다. 다만 CROW와 같은 다중 공진 구조 전체에는 단일 Lorentzian 모델이 일반적으로 적합하지 않습니다.

# **3. Propagation Loss Sweep**

위의 Q factor가 타당한지 확인하기 위해 2, 5, 10, 20, 30, 40, 50 dB/cm의 전파 손실을 대상으로 두 가지 실험을 진행하였습니다.

- Fixed coupling: 2 dB/cm에서의 Critical κ를 고정한 후 내부 손실만 증가
- Critical coupling: 각 손실에 따라 κ를 재계산하여 Critical coupling 유지

선형 power attenuation coefficient를 $\alpha_i$라 하면

$$
\alpha_i=\frac{\ln10}{10}\alpha_{\mathrm{dB}},\qquad
\alpha_c=-\frac{\ln(1-\kappa^2)}{L}
$$

$$
Q_L=\frac{2\pi n_g}{\lambda(\alpha_i+\alpha_c)}
$$

입니다. 위 식은 감쇠율에 기반한 Q이며, 좁은 공진에서는 스펙트럼의 FWHM으로 구한 Q와 대응됩니다. FWHM은 dB가 아닌 Linear Power에서 dip의 절반 깊이를 기준으로 추출하였습니다.

| Loss (dB/cm) | Critical κ | Critical Loaded Q (이론) | FWHM (pm, 이론) |
|---:|---:|---:|---:|
| 2 | 0.038023 | 187,561 | 8.23 |
| 5 | 0.060086 | 75,024 | 20.57 |
| 10 | 0.084898 | 37,512 | 41.15 |
| 20 | 0.119847 | 18,756 | 82.30 |
| 30 | 0.146518 | 12,504 | 123.45 |
| 40 | 0.168880 | 9,378 | 164.60 |
| 50 | 0.188475 | 7,502 | 205.75 |

총 14개 조건에서 PhotonForge 스펙트럼으로부터 추출한 Loaded Q와 이론값의 상대오차가 0.1% 미만으로 나타났습니다. Fixed coupling에서는 손실이 증가할수록 Undercoupling으로 이동하면서 ER이 감소하였고, Critical coupling에서는 선폭이 증가하면서 깊은 dip을 유지하였습니다.

특히 FWHM은 Fixed coupling에서 $\alpha_i+\alpha_c$에 비례하고, Critical coupling에서는 $2\alpha_i$에 비례하기 때문에 손실에 대한 기울기가 약 2배 차이 나는 것을 확인하였습니다.

Critical coupling의 ER이 손실 증가에 따라 수치상 커지는 현상은 실제 ER 개선으로 해석하지 않았습니다. 이상적인 공진점에서의 투과율은 0이며 유한한 파장 샘플링이 추출된 최소값에 영향을 미칩니다.

![Propagation Loss 이론](./figures/Circular_MRR_Loss_Theory.png)

![Propagation Loss에 따른 Spectrum 비교](./figures/Circular_MRR_Loss_Spectrum_Comparison.png)

![Q factor 및 FWHM 비교](./figures/Circular_MRR_Loss_Quantitative_Analysis.png)

# **4. Local Mode Solver를 통한 Optical Parameter 추출**

이전까지는 Effective index와 Group index를 가정하였는데, 실제 400 nm × 220 nm 도파로 단면에서는 어떠한 값이 나오는지 확인해보겠습니다.

Tidy3D Local Mode Solver를 통해 quasi-TE₀, quasi-TM₀ 모드를 계산하였습니다. 전파 방향은 x축이며 단면은 y-z 평면입니다. TE₀에서는 Ey가, TM₀에서는 Ez가 지배적으로 나타났습니다.

1520~1580 nm 범위를 5 nm 간격으로 계산하여 다음 식으로 Group index를 추출하였습니다.

$$
n_g=n_{\mathrm{eff}}-\lambda\frac{dn_{\mathrm{eff}}}{d\lambda}
$$

1550 nm, 10 nm 격자에서 TE₀의 $n_{\mathrm{eff}}=2.244531$, $n_g=4.230386$을 얻었습니다. TM₀에서는 각각 1.696437, 3.372552를 얻었습니다.

![TE₀ / TM₀ Mode Profile](./figures/SOI_Waveguide_Mode_Profiles.png)

![Waveguide Dispersion](./figures/SOI_Waveguide_Dispersion.png)

## **4-1. Grid Convergence**

| Grid (nm) | Effective index (TE₀) | Group index | FSR (nm) |
|---:|---:|---:|---:|
| 20 | 2.270361 | 4.225181 | 18.099566 |
| 10 | 2.244531 | 4.230386 | 18.077298 |
| 5 | 2.232351 | 4.233699 | 18.063154 |

FSR은 다음 식으로 계산하였습니다.

$$
\mathrm{FSR}\approx\frac{\lambda^2}{n_g L}
$$

10 nm와 5 nm 결과의 차이는 Effective index에서 약 0.55%, Group index에서 약 0.08%였습니다. Effective index에는 아직 격자 의존성이 남아 있기 때문에 완전한 수렴이라고 보기에는 어렵습니다.

기존 [CROW 연구](https://github.com/RicardoSon66/CROW-Coupling-Analysis)에서 FSR을 통해 추출한 $n_g=4.244$와 이번 5 nm 격자 결과의 차이는 약 0.24%였습니다. 다만 직선 도파로와 Ring의 차이가 있으므로 동일 구조에 대한 독립적인 검증은 아닙니다.

이후 분석에서는 5 nm 격자의 $n_{\mathrm{eff}}=2.23235121$, $n_g=4.23369863$을 사용하였습니다.

# **5. Even/Odd Supermode를 이용한 Gap–Coupling 분석**

두 개의 동일한 도파로를 가까이 배치하면 각 도파로의 TE₀ 모드가 결합하여 Even과 Odd Supermode가 형성됩니다. Even은 Ey가 동일 위상이며 Odd는 반대 위상을 가집니다. 여기서 Odd Supermode는 개별 도파로의 TE₁ 모드가 아니라 두 TE₀ 모드의 반대칭 결합이라는 점을 구분해야 합니다.

두 Supermode의 Effective index 차이를 이용하여 단위 길이당 결합률 $C$를 계산할 수 있습니다.

$$
C=\frac{\pi}{\lambda}|n_{\mathrm{even}}-n_{\mathrm{odd}}|
$$

$$
\kappa=|\sin(CL_c)|,\qquad L_\pi=\frac{\pi}{2C}
$$

200 nm gap, 10 nm 격자에서 초기 계산 결과는 다음과 같습니다.

| 항목 | 결과 |
|---|---:|
| Even Effective index | 2.2644965084 |
| Odd Effective index | 2.2076188562 |
| Δn_eff | 0.0568776522 |
| Coupling rate (1/μm) | 0.11528156 |
| 100% Coupling length (μm) | 13.625738 |
| 50% Coupling length (μm) | 6.812869 |

![Gap 200 nm에서의 Even / Odd Supermode](./figures/Coupled_Waveguide_Supermodes_Gap200nm.png)

## **5-1. 수치적 문제점 발견 및 해결**

Gap을 100~600 nm로 Sweep하였을 때 550 nm까지는 결합률이 감소하였으나 600 nm에서는 오히려 증가하였습니다. 격자를 10 nm에서 5 nm로 줄였음에도 불구하고 550~600 nm에서 이상 현상이 남아 있었습니다.

600 nm에서 Mode profile을 확인해보니 두 도파로에 대칭적으로 분포해야 하는 전기장이 각각 한쪽 도파로에 집중되어 있었습니다.

왜 이러한 현상이 발생할 수 있을까요? 두 도파로의 전파상수가 미세하게 다르다고 가정하면 Coupled Mode Theory에 의해 고유값 분할은

$$
\Delta\beta=\sqrt{4C^2+(\beta_1-\beta_2)^2}
$$

가 됩니다. 즉 두 도파로의 전파상수가 일치하지 않는 경우 분할이 전부 coupling에 의해 발생한 것으로 해석할 수 없습니다. 이번 문제는 약결합 영역에서 수치적 비대칭성이 영향을 주었을 가능성이 있다고 판단하였습니다.

이를 개선하기 위해 y=0 평면에 Symmetry Boundary를 적용하여 두 모드를 독립적으로 계산하였습니다. Tidy3D의 벡터장 대칭 부호 기준으로 Ey-even은 (0, -1, 0), Ey-odd는 (0, 1, 0)을 사용하였습니다.

| Gap 600 nm | 기존 5 nm 격자 | Symmetry 적용 5 nm |
|---|---:|---:|
| Δn_eff | 0.011579 | 0.002745850 |
| Coupling rate (1/μm) | 0.023469 | 0.005565382 |

대칭 조건 적용 후 좌우 대칭적인 Mode profile을 얻었으며 전체 Gap Sweep에서도 비정상적인 결합률 증가가 사라졌습니다. 다만 대칭 조건에서의 추가적인 격자 수렴성 검증과 수치적 비대칭의 정확한 발생 원인 규명은 남아 있습니다.

![Symmetry Boundary 적용 전후 비교](./figures/Dual_Waveguide_Symmetry_Comparison.png)

## **5-2. Exponential Fitting**

5 nm 격자 및 대칭 조건을 적용하여 100~600 nm의 11개 Gap을 다시 계산하였습니다. Evanescent field에 의한 결합률의 감쇠를 다음과 같이 모델링하였습니다.

$$
C(g)=Ae^{-Bg}
$$

로그 영역에서 선형 fitting을 진행한 결과

$$
\boxed{C(g)=0.510595e^{-7.58192g}}
$$

를 얻었습니다. $g$의 단위는 μm, $C$의 단위는 μm⁻¹입니다.

| Fitting parameter | 결과 |
|---|---:|
| A (1/μm) | 0.510595 |
| B (1/μm) | 7.58192 |
| RMSE (1/μm) | 0.00754 |
| R² (Linear) | 0.990402 |
| R² (Log) | 0.997937 |
| 평균 상대오차 | 4.581636% |
| 최대 상대오차 | 8.994204% |

위 오차는 계산된 데이터에 대한 fitting 오차이지 실제 소자와의 오차는 아닙니다.

![Gap–Coupling Exponential Fitting](./figures/Gap_Coupling_Exponential_Fitting.png)

# **6. Circular / Racetrack의 결합 특성 비교**

평행 도파로에서 추출한 결합률을 원형 Ring에 어떻게 적용할 수 있을까요? 원형 Ring은 Bus와의 간격이 위치에 따라 변하기 때문에 이를 국소적인 Gap으로 근사하였습니다.

$$
g(x)\approx g_0+R-\sqrt{R^2-x^2}
$$

$$
\theta_{\mathrm{circ}}\approx\int_{-R}^{R}C(g(x))\,dx
$$

Racetrack은 직선 결합 구간이 추가되므로

$$
\theta_{\mathrm{race}}\approx\theta_{\mathrm{circ}}+C(g_0)L_c
$$

이고 최종 field coupling coefficient는 $\kappa\approx|\sin\theta|$로 추정하였습니다. 위 모델은 위상 정합과 국소 평행 도파로 근사를 가정하며, 적분 중 600 nm를 초과하는 Gap에서는 지수 모델을 외삽하였습니다.

기존 구조와 동일하게 Gap 200 nm를 적용한 결과입니다.

| 항목 | Circular | Racetrack |
|---|---:|---:|
| Field coupling | 0.223950 | 0.532964 |
| Power coupling | 5.0154% | 28.4050% |
| Through 최소 투과율 (dB) | -0.4886 | -0.0898 |

Racetrack의 Power coupling이 약 5.66배 증가하였음에도 Through dip은 오히려 얕아졌습니다. 이는 전파 손실을 2 dB/cm로 가정한 이번 모델에서 두 구조 모두 Overcoupling 상태이기 때문입니다.

즉 기존 연구에서 coupling length를 늘리면 ER이 개선된다고 설명하였는데, 이는 Undercoupling에서 Critical coupling으로 접근하는 경우에는 가능하지만 일반적인 결론으로 보기에는 어렵습니다. 기존 Meep 결과의 정확한 원인이나 결합 상태까지 이번 모델로 확정할 수는 없습니다.

![Circular / Racetrack Coupling 비교](./figures/Circular_Racetrack_Coupling_Comparison.png)

![Gap 200 nm에서의 Transmission Spectrum](./figures/Circular_Racetrack_Final_Spectrum.png)

# **7. Critical Coupling을 위한 Gap 역설계**

이제 Gap을 계속 줄이는 것이 아니라 위에서 구한 coupling 모델을 역으로 계산하여 Critical coupling을 만족하는 Gap을 찾았습니다.

$$
\kappa(g)=\sqrt{1-a^2}
$$

SciPy의 brentq를 이용하여 100~600 nm 범위에서 해를 구한 후 PhotonForge RingModel에 적용하였습니다.

| Parameter | Circular 기존 | Circular 최적화 | Racetrack 기존 | Racetrack 최적화 |
|---|---:|---:|---:|---:|
| Gap (nm) | 200 | 434.970 | 200 | 543.698 |
| Field κ | 0.223950 | 0.038023 | 0.532964 | 0.041492 |
| Power coupling (%) | 5.015378 | 0.144571 | 28.405024 | 0.172158 |
| Resonance (nm) | 1554.4574 | 1554.4574 | 1548.2942 | 1548.2942 |
| Mean FSR (nm) | 18.1695 | 18.1695 | 15.2856 | 15.2856 |
| FWHM (pm) | 152.944 | 8.389 | 805.171 | 8.318 |
| Loaded Q | 10,164 | 185,289 | 1,923 | 186,133 |
| ER (dB) | 0.489 | 30.011 | 0.089 | 31.563 |

Q factor가 두 구조 모두 약 18만으로 비슷하게 나온 이유는 Critical coupling에서 $Q_L=Q_i/2$이고 동일한 단위 길이당 손실 및 Group index를 사용하였기 때문입니다. 이는 실제 제작 소자의 Q factor가 아니라 이상적인 Compact Model의 예측값입니다.

또한 위의 최적화된 스펙트럼은 계산된 Critical κ를 직접 입력한 결과로, 예측 Gap에서의 실제 곡선 결합부를 별도의 전자기장 해석으로 검증한 것은 아닙니다.

![Critical Gap 최적화 전후 Spectrum](./figures/MRR_Critical_Gap_Optimization.png)

# **8. 결론 및 한계점**

이번 연구에서는 Local Mode Solver를 통해 도파로의 Effective/Group index와 Supermode 분할을 구한 뒤, Gap–Coupling 관계를 추출하여 PhotonForge의 Compact Model에 연결하였습니다. 이를 통해 단순히 시뮬레이션을 반복하는 방식이 아니라 이론적으로 설계 조건을 예측하고 스펙트럼을 계산하는 과정을 진행할 수 있었습니다.

- Under / Critical / Overcoupling 및 전파 손실에 따른 Q, FWHM, ER 변화를 분석하였습니다.
- 약결합 영역의 비정상적인 모드 분포 및 결합률 문제를 발견하고 대칭 경계 조건을 적용하여 개선하였습니다.
- Gap 434.97 nm(Circular), 543.70 nm(Racetrack)에서 Critical coupling이 가능할 것으로 예측하였습니다.
- 가정한 2 dB/cm 손실 조건에서 ER 30 dB 이상의 Compact Model 결과를 얻었습니다.

한계점 및 아쉬운 점은 다음과 같습니다.

- 직선 도파로의 굴절률과 일정한 재료 굴절률을 사용하였으며, 실제 Ring의 굽힘 분산과 재료 분산은 별도로 고려하지 않았습니다.
- 결합률 모델은 평행 도파로를 기준으로 하였으며, 곡선 결합부의 위상 불일치 및 추가 산란 손실은 고려하지 않았습니다.
- 전파 손실 2 dB/cm는 가정값입니다. 굽힘 복사 손실, 측벽 거칠기 및 결합부 손실까지 포함한 실제 Q factor는 달라질 수 있습니다.
- 5 nm 격자에서도 절대 Effective index의 수치적 변동이 남아 있으며, 대칭 조건에서의 추가적인 결합률 수렴성 검증이 필요합니다.
- 예측한 Critical gap과 ER은 새로운 3D FDTD 혹은 제작 및 측정으로 검증하지 않았습니다.

## **9. 연구 파일**

이번 연구에 사용한 Notebook 및 결과 파일은 다음과 같습니다. Notebook에는 실행 결과도 포함되어 있으며, 재실행 시 결과 파일은 실행 위치를 기준으로 생성됩니다.

| Notebook | 분석 내용 |
|---|---|
| [01_Circular_Ring_Model.ipynb](./notebooks/01_Circular_Ring_Model.ipynb) | 결합 상태 및 RingModel |
| [02_Propagation_Loss_Sweep.ipynb](./notebooks/02_Propagation_Loss_Sweep.ipynb) | 전파 손실 및 Q factor |
| [03_Local_Mode_Solver.ipynb](./notebooks/03_Local_Mode_Solver.ipynb) | 모드 및 굴절률 추출 |
| [04_Gap_Coupling_Analysis.ipynb](./notebooks/04_Gap_Coupling_Analysis.ipynb) | Supermode, 결합률 fitting 및 Critical Gap 설계 |

- [전체 그래프 (PNG)](./figures/)
- [전체 수치 데이터 (CSV, JSON)](./data/)
- [Gap–Coupling 모델 파라미터](./data/Gap_Coupling_Model.json)
- [최종 성능 비교](./data/MRR_Final_Performance_Comparison.csv)
- [Critical Gap 설계 결과](./data/MRR_Critical_Gap_Optimization.csv)

기존 Meep 분석: [README_Meep.md](./README_Meep.md)
