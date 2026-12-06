---
title: "CellGemma: 평균 반응을 넘어서는 세포 반응 예측"
description: "CellGemma의 모델 구조, 두 손실 함수, 학습 데이터와 49% 대 33% 벤치마크를 원문 그림과 함께 읽는다."
date: 2026-12-06
slug: cellgemma
lang: ko
tags: [perturbation]
---

**TL;DR** — CellGemma는 약물이나 유전적 교란 등으로 생기는 전사체 반응을 예측하는 Gemma 4 기반 모델이다. 집단의 평균 반응을 기준점으로 삼고, 특정 세포 맥락에서 추가로 달라지는 발현을 예측한다. 기술 보고서의 32개 평가 설정에서 Pearson Δ의 **normalized recovery**는 **48.9%**로, 평균 반응 기준선의 **32.7%**보다 높았다. [기술 보고서](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=1)

## 모델 구조

같은 약물에 노출된 세포들이 공유하는 반응도 있고, 세포마다 다르게 반응하는 부분도 있다. CellGemma는 이미 관측된 평균 반응을 **mean-shift baseline**으로 두고, 각각의 세포에서 관측되는 추가 변화량을 **residual**로 본다. 최종 발현 예측은 평균 반응을 반영한 기준 발현에 예측 잔차를 더한 값이다. [기술 보고서 Figure M.1](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=24)

<figure style="margin:1.5rem 0">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 252" width="540" height="252" style="display:block;width:100%;height:auto" role="img" aria-labelledby="cg-model-title cg-model-desc">
    <title id="cg-model-title">CellGemma 모델 흐름</title>
    <desc id="cg-model-desc">처리 전 세포 상태, 자극 정보, 평균 반응을 받아 Gemma 4가 발현 변화 방향을 예측하고, 별도의 디코더가 그 크기를 복원해 최종 발현에 반영한다.</desc>
    <rect x="1" y="1" width="538" height="250" rx="14" fill="#f9faf7" stroke="#d7ded6"/>
    <g font-family="system-ui,sans-serif" text-anchor="middle" fill="#222a25">
      <rect x="22" y="17" width="496" height="44" rx="8" fill="#eaf0e9"/>
      <text x="270" y="45" font-size="17">Control expression + perturbation + mean shift</text>
      <path d="M270 65v12m-5-5 5 5 5-5" fill="none" stroke="#245a4a" stroke-width="2"/>
      <rect x="22" y="84" width="496" height="46" rx="8" fill="#dceae2"/>
      <text x="270" y="113" font-size="17" font-weight="600">Gemma 4 E4B → ranked genes with ↑ / ↓</text>
      <path d="M270 134v12m-5-5 5 5 5-5" fill="none" stroke="#245a4a" stroke-width="2"/>
      <rect x="22" y="153" width="496" height="44" rx="8" fill="#eaf0e9"/>
      <text x="270" y="181" font-size="17">Expression decoder → numerical residual</text>
      <text x="270" y="227" font-size="17" font-weight="600" fill="#245a4a">Baseline + residual = predicted expression</text>
    </g>
  </svg>
  <figcaption><small><strong>모델 흐름.</strong> Gemma가 어느 유전자가 어느 방향으로 변하는지 고르고, 디코더가 변화 크기를 수치로 복원한다. <a href="https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=24">Figure M.1</a>을 바탕으로 재구성했다.</small></figcaption>
</figure>

**유전자 발현을 토큰으로 표현한다.** 처리 전 발현 프로필은 발현량에 따라 정렬된 유전자 목록인 *cell sentence*로 표현한다. Gemma 4 E4B의 어휘에 약 2만 개의 유전자 전용 토큰을 추가해, 하나의 유전자 기호가 여러 조각으로 쪼개지는 문제를 줄였다. 모델은 세포 상태와 처리 정보, 평균 반응을 입력받아 기준선보다 더 많이 또는 더 적게 발현될 유전자를 부호와 순서가 있는 목록으로 생성한다. [기술 보고서 §M.1](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=20)

**연속값은 별도 디코더에서 복원한다.** 첫 단계의 출력은 유전자별 변화 방향과 순위다. 데이터셋별 발현 디코더는 이를 수치 잔차로 바꾼다. 이 구분은 결과 해석에도 중요하다. 유전자의 순서를 그럴듯하게 맞추는 것과 각 유전자의 발현 변화량을 정확히 맞추는 것은 서로 다른 문제다. [기술 보고서 §M.1](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=28)

## 손실 함수

- **Gemma의 토큰 예측 손실.** 지도 미세조정에서는 정답 잔차 목록의 다음 토큰에 높은 확률을 주도록 negative log-likelihood를 최소화한다. 손실은 정답 쪽 토큰에 적용되고, 입력으로 주어진 조건은 제외된다. 이 목적 함수가 학습하는 것은 어떤 유전자를 어떤 부호와 순서로 출력할지다. [기술 보고서의 학습 설명](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=23)
- **디코더의 비대칭 평균제곱오차.** 디코더는 예측한 수치 잔차와 관측된 잔차의 차이를 줄인다. 관측값보다 변화의 절댓값을 크게 예측하면 더 큰 페널티를 준다. 증가와 감소 모두에서 변화의 크기를 과장하는 예측을 억제하는 설계다. [기술 보고서 식 M.10](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=28)

## 학습 데이터

**Continued pretraining (CPT)**에서는 단일세포 아틀라스에서 유전자 토큰과 발현 패턴을 학습했다. Figure A.1에 따르면 원천 세포 **445.7M**개에서 사전학습 예시 **245.1M**개를 만들었다. 유전자 기능 자료인 WikiCrow도 보조 입력으로 사용했으며, 아래 두 아틀라스의 세포 수와는 집계 단위가 다르다. [기술 보고서 Figure M.1b](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=24) · [Figure A.1](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=48)

**Supervised fine-tuning (SFT)**의 10개 perturbation 데이터셋은 약물, 유전적 교란, 사이토카인, 임상 치료를 다룬다. Figure A.1에 표시된 원천 규모는 **119.4M**, 학습용 예시는 **10.7M**이다. 아래 화살표는 *원천 규모 → 학습용 예시*를 뜻한다. LINCS L1000의 원천 수치는 벌크 프로필이며, 나머지 행의 원천 수치는 단일세포 규모다. M은 백만, k는 천 단위다. [기술 보고서 Figure A.1](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=48) · [Table M.4](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=31)

| 데이터셋 | 원천 → 학습 예시 | Perturbation 종류 |
| --- | ---: | --- |
| CZ CELLxGENE + Human Cell Atlas | 143.4M → 143.4M | 사전학습 아틀라스 · 무처리 참조 |
| scBaseCount | 302.3M → 101.6M | 사전학습 아틀라스 · 무처리 참조 |
| Tahoe-100M | 100.6M → 5.8M | 소분자 약물 |
| LINCS L1000 | 2.0M → 1.1M | 소분자 약물 · 벌크 전사체 |
| EmeraldBay | 1.8M → 631k | 소분자 약물 |
| SciPlex 3 | 799k → 143k | 소분자 약물 |
| Norman Combinatorial CRISPRa | 110k → 21k | 유전자 활성화 |
| Nadig & Replogle Perturb-seq | 약 2.5M → 71k | 유전자 억제 |
| Virtual Cell Challenge (H1) | 400k → 61k | 유전자 억제 |
| Parse 10M PBMC | 9.7M → 2.2M | 사이토카인 자극 |
| Dong PBMC | 104k → 28k | 사이토카인 자극 |
| TISCH2 Cohorts | 1.4M → 699k | 임상 암 치료 |

Nadig & Replogle 행은 원문에서 세포주별로 표시한 네 항목의 반올림 수치를 합친 값이다. TISCH2의 규모는 Figure A.1의 집계이며, 코호트 분할은 학습 11개와 별도 평가 9개였다. 암 세포주와 면역세포에 데이터가 집중돼 있어 다른 조직이나 질환으로의 일반화는 별도로 평가할 필요가 있다. [Figure A.1](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=48) · [Table A.1](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=47)

## 49% 대 33%를 어떻게 읽을까

<figure style="margin:1.5rem 0">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 194" width="540" height="194" style="display:block;width:100%;height:auto" role="img" aria-labelledby="cg-score-title cg-score-desc">
    <title id="cg-score-title">CellGemma 48.9% 대 mean-shift baseline 32.7%</title>
    <desc id="cg-score-desc">32개 holdout 설정에서 Pearson Δ를 정규화한 회복률을 0에서 100퍼센트 축에 표시했다.</desc>
    <rect x="1" y="1" width="538" height="192" rx="14" fill="#f9faf7" stroke="#d7ded6"/>
    <g font-family="system-ui,sans-serif" fill="#222a25">
      <text x="22" y="34" font-size="17" font-weight="600">Pearson Δ · Normalized recovery</text>
      <g stroke="#d7ded6" stroke-width="1">
        <path d="M160 49v103m82-103v103m82-103v103m82-103v103m82-103v103"/>
      </g>
      <text x="22" y="82" font-size="16">CellGemma</text>
      <text x="22" y="128" font-size="16">Mean shift</text>
      <rect x="160" y="62" width="160.392" height="26" rx="3" fill="#245a4a"/>
      <rect x="160" y="108" width="107.256" height="26" rx="3" fill="#aebdb0"/>
      <text x="330" y="82" font-size="16" font-weight="700">48.9%</text>
      <text x="277" y="128" font-size="16" font-weight="700">32.7%</text>
      <g font-size="13" text-anchor="middle" fill="#536158">
        <text x="160" y="173">0%</text>
        <text x="242" y="173">25%</text>
        <text x="324" y="173">50%</text>
        <text x="406" y="173">75%</text>
        <text x="488" y="173">100%</text>
      </g>
    </g>
  </svg>
  <figcaption><small><strong>Pearson Δ 비교.</strong> 32개 평가 설정에서 CellGemma는 48.9%, 평균 반응 기준선은 32.7%를 기록했다. <a href="https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=7">Figure 3a</a>의 수치를 사용해 다시 그렸다.</small></figcaption>
</figure>

Pearson Δ는 관측한 발현 변화와 예측한 발현 변화가 얼마나 비슷한지 비교한다. **Normalized recovery**는 이 점수를 무변화 예측(0%)과 실험 반복 간 일치도로 추정한 상한(100%) 사이에 놓는다. 따라서 48.9%는 유전자의 절반을 맞혔다는 뜻과 다르다. 이 비교에서 CellGemma는 기준선보다 **16.2%p** 높았다. 연구진은 전체 유전자의 순위 분별력을 보는 ROC-AUC에서는 다른 방법들이 더 높은 값을 보였다고 보고했다. [기술 보고서 Figure 3a](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=7) · [Corollary Labs 해설](https://corollary-labs.com/cellgemma)

## 실험 결과가 보여준 범위

연구진은 모델이 우선순위를 매긴 일부 후보를 갑상선암 세포주에서 검증했다. 일부 조건에서 표면 항원 발현이 증가했고, CAR T 세포의 암세포 살상 효과는 세포주마다 달랐다. 모델이 후속 실험에 올릴 가설을 좁힐 수 있다는 사례이며, 환자 수준의 반응을 평가한 실험은 아니다. [Google DeepMind 실험 소개](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) · [기술 보고서의 한계](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=16)
