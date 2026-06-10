# Selto CUA KPI

**Selto Vision Computer-Use-Agent(CUA) 모델 성능지표.** Google **Gemma-4 (E4B)** 베이스에
CUA 데이터를 적용해 UI grounding·작업 수행 성능을 고도화한 최종 모델(**v10**)의 표준 벤치마크 성능을 정리한다.

- **Base model**: `unsloth/gemma-4-E4B-it` (Google, open weights)
- **Final model**: `gemma-cua-dpo-v10-joint-merged`
- **학습 방식**: 2-stage joint SFT (Stage1 grounding 전량 → Stage2 episode + grounding 30% rehearsal) + DPO self-evolution, teacher 모델 추론(CoT) 증류
- **평가**: vLLM 배치 추론, image tokens = 1120, 공개 테스트셋 전량

---

## 1. 최종 성능 (v10) — 표준 공개 벤치마크 5종

| Benchmark | Accuracy | 설명 |
|---|---:|---|
| **ScreenSpot-v2** | **86.3%** | 표준 UI 요소 grounding (desktop/web/mobile) |
| GroundUI | 79.7% | UI 요소 지목 정확도 |
| WebClick | 78.1% | 웹 UI 클릭 정확도 |
| ScreenSpot-Pro | 19.5% | 고해상도·소형 타깃 전문 SW (고난도) |
| OSWorld-G | 9.6% | 실제 OS 환경 grounding (고난도) |

> ScreenSpot-v2 세부: desktop 87.4% (292/334) · web 83.9% (366/436) · mobile 87.8% (440/501)

![5종 벤치마크](figures/fig2_v9_vs_v10.png)

---

## 2. 버전별 성능 추이 (baseline → v10)

CUA 데이터 파인튜닝을 반복(v7 → v8 → v9 → v10)하며 grounding 성능을 점진적으로 끌어올렸다.

| 버전 | ScreenSpot-v2 | 비고 |
|---|---:|---|
| baseline (원본 E4B) | 57.5% | 미학습 Gemma-4 |
| v7 | 66.9% | 초기 SFT |
| v8 | 74.9% | SFT + DPO |
| v9 | 79.3% | sequential 학습 (grounding 망각 발생) |
| **v10** | **86.3%** | **joint 학습으로 망각 해결 (최종)** |

![버전별 추이](figures/fig4_version_progress.png)

> ScreenSpot-v2 (image tokens 1120) 기준.

---

## 3. v9 → v10: grounding 망각 해결

기존 sequential 학습(grounding → episode 순차)은 episode 단계에서 grounding 능력을 **망각**했다.
v10은 **joint 학습**(grounding 강한 베이스에서 출발 + grounding 30% 상시 혼합)으로 이를 해결,
에피소드(작업 수행) 능력을 더하면서도 ScreenSpot-v2 86.3%를 유지했다.

| 학습 구조 | ① grounding SFT | ② +episode | ③ +DPO (최종) |
|---|---:|---:|---:|
| 기존 Sequential (v9) | 87.0% | 80.5% | 79.3% |
| **신규 Joint (v10)** | 87.0% | 86.3% | **86.3%** |

![망각 해결](figures/fig1_forgetting.png)

---

## 4. 학습 데이터

복수의 CUA grounding·episode 데이터셋(총 438.6 GiB)을 통합해 단계별로 사용했다.

| 단계 | 데이터 | 규모 |
|---|---|---:|
| Stage1 | grounding 전량 SFT | 약 182만 건 |
| Stage2 | joint SFT (episode + grounding 30% rehearsal) | 약 70만 건 |
| DPO | self-evolution 선호쌍 (실패 수확) | 약 2.8만 쌍 |

> 데이터 구성: UI grounding · 멀티턴 episode · teacher 추론(CoT) 증류 데이터로 구성 (세부 소스명 비공개)

![데이터 구성](figures/fig3_data_composition.png)

---

## 평가 조건 (재현성)

- **엔진**: vLLM (tensor parallel = 4, H100 80GB × 4)
- **image tokens**: 1120 (학습값과 일치)
- **테스트셋**: ScreenSpot-v2 (1,272) · ScreenSpot-Pro (1,581) · GroundUI (1,000) · WebClick (1,639) · OSWorld-G (564) — 전량 평가
- **좌표 정규화**: 화면 절대좌표 → 상대좌표 [0,1000]

---

## Acknowledgement

**사사번호 (Grant No.): RQT-25-090196**

> 이 성과는 정부(과학기술정보통신부)의 재원으로 AI컴퓨팅자원활용기반강화(GPU 임차 지원) 사용자 지원사업의 지원을 받아 수행된 연구임.

> This research was supported by the AI Computing Infrastructure Enhancement (GPU Rental Support) User Support Program funded by the Ministry of Science and ICT (MSIT), Republic of Korea.
