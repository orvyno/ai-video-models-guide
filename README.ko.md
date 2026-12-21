# 2026년 12월 AI 비디오 모델 사양·요금 가이드: Kling 4.5, Seedance 2.6, Muse Video 2, HappyWan

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português](README.pt.md) · **한국어**

2026년 12월 주요 멀티모달 AI 비디오 모델 4종의 공식 사양, 멀티모달 참조 한도, 그리고 [MixVio AI](https://mixvio.ai/ko/models) 기준 실제 크레딧 및 USD 환산 비용 비교표입니다.

## 사양·비용 비교표 (2026-12-20 확인)

| 모델 | 제공업체 | 길이 | 해상도 | 입력 및 참조 한도 | 자체 오디오 | 편집 / 연장 | MixVio 크레딧 (USD 약 $0.027–$0.04/cr) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Kling 4.5 Preview](https://mixvio.ai/ko/models/kling-4-5)** | Kuaishou | **3–45초** | 480p 초안, 1080p HD | 텍스트(22,000자), 시작·선택 끝 프레임 | 항상 켜짐(다국어 립싱크·SFX·음악) | 480p 초안 → 1080p 업그레이드 | 6–311 크레딧 (5초 480p = 9 / 약 $0.24–$0.36; 5초 1080p = 35 / 약 $0.93–$1.40) |
| **[Seedance 2.6](https://mixvio.ai/ko/models/seedance-2-6)** | ByteDance | **4–30초** | 720p, 1080p, **네이티브 4K** | 텍스트, 시작·끝 프레임 또는 **최대 50개 참조**(이미지 30, 영상 10, 오디오 10) | 기본 켜짐(전환 가능) | 4–30초 영상 편집 + 연장 | 31–1,266 크레딧 (5초 720p = 43; 5초 4K = 171 / 약 $4.56–$6.84) |
| **[Muse Video 2](https://mixvio.ai/ko/models/muse-video-2)** | Meta | **4–30초** | 720p (24fps) | 텍스트(10,000자), 시작 이미지, **이미지 20 + 오디오 5** / 편집 **영상 1–5개** | 항상 켜짐(대사·SFX·공간음) | 지시 기반 영상 편집(1–5개) + 자체 연장 | 7–173 크레딧 (4초 = 7; 5초 = 9 / 약 $0.24–$0.36; 10초 = 17 / 약 $0.45–$0.68) |
| **[HappyWan / Prime](https://mixvio.ai/ko/models/happy-wan)** | Alibaba | **2–45초** | 480p, 720p, 1080p | 텍스트(25,000자), 시작·끝 프레임 또는 **최대 70개 참조**(사진 50, 영상 10, 오디오 10) | 기본 켜짐(30+ 언어) | 텍스트 기반 영상 편집 및 연장 | 4–315 Standard (5–441 Prime) |

[MixVio AI](https://mixvio.ai/ko/models)에서는 생성 전 정확한 크레딧 견적을 표시하며, 실패한 작업의 예약 크레딧은 자동 반환됩니다.
