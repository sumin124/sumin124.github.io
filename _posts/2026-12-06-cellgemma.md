---
title: "CellGemma: 평균 반응을 넘어서는 세포 반응 예측"
description: "CellGemma의 residual prediction과 평균 반응 기준선, 그리고 갑상선암 세포주 검증의 의미를 정리했다."
date: 2026-12-06
slug: cellgemma
lang: ko
tags: [perturbation]
---

**TL;DR** — CellGemma는 perturbation 이후의 유전자 발현 변화를 예측하는 모델이다. 집단의 평균 반응을 기준점으로 삼고, 개별 세포 맥락이 그 평균에서 얼마나 벗어나는지 학습한다. 기술 보고서에서 이런 접근은 32개 평가 설정의 평균 기준선을 넘어섰지만, 지표와 세포 맥락에 따라 결과가 달랐다. [기술 보고서](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=1)

## 무엇을 예측하나

같은 약물을 처리해도 출발 상태가 다른 세포는 서로 다르게 반응한다. CellGemma가 다루는 질문은 **처리 전 세포 상태와 perturbation 정보가 주어졌을 때 어떤 유전자의 발현이 달라질까**다. 연구진은 Gemma 4를 바탕으로 약물, 유전적 교란, 사이토카인 등 서로 다른 종류의 자극에 대한 전사체 반응을 한 모델에서 다뤘다. [Google DeepMind 소개](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

## 평균 반응을 먼저 설명하고, 나머지를 학습한다

여러 perturbation에 공통으로 나타나는 변화는 단순 평균으로도 어느 정도 설명할 수 있다. CellGemma는 이 **mean-shift baseline**에서 출발해, 특정 세포와 perturbation의 조합에서 추가로 달라지는 발현 패턴을 **residual**로 예측한다. 평균 자체가 강한 기준선이라면, 모델을 평가할 때도 그 평균 이상으로 얼마나 설명했는지가 중요해진다. [기술 보고서 §2](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=4) · [Corollary Labs 해설](https://corollary-labs.com/cellgemma)

## 49%를 어떻게 읽을까

보고서 Figure 3에서 CellGemma의 **normalized recovery**는 **49%**, mean-shift baseline은 **33%**였다. 두 수치는 32개 holdout 설정에서 발현 변화의 상관관계(Pearson Δ)를 실험 반복의 재현성으로 정규화한 결과다. 정확도나 유전자 적중률로 읽으면 의미가 달라진다. 전체 유전자의 순위를 평가하는 ROC-AUC에서는 CellGemma가 최고 성능을 보이지 않았다. [기술 보고서 Figure 3](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=7) · [Corollary Labs 해설](https://corollary-labs.com/cellgemma)

## 실험 결과와 남은 질문

연구진은 모델이 우선순위를 매긴 일부 후보를 갑상선암 세포주에서 검증했다. 일부 조건에서 표면 항원 발현이 증가했고, CAR T 세포의 암세포 살상 효과는 세포주마다 달랐다. 이 결과는 모델이 후속 실험에 올릴 가설을 좁히는 데 쓸 수 있음을 보여준다. 환자 반응으로 일반화하려면 추가 근거가 필요하다. [Google DeepMind 실험 소개](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) · [기술 보고서의 한계 논의](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf#page=16)

후속 perturbation 논문과 비교할 때는 **어떤 평균과 비교했는가**, **무엇을 통째로 holdout했는가**, **다른 지표에서도 이득이 이어지는가**가 비교 기준이 된다.
