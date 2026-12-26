# Changelog

## v3 (2026-12-27)
- **초기 공개 번들 업로드**
  - `templates/template_v3.excalidraw`: 편집 가능한 Excalidraw 종목 분석 카드 원본 템플릿 (30 elements)
  - `templates/template_v3_preview.png`: v3 템플릿 고해상도 미리보기 이미지
  - `docs/spec_and_pipeline_v3.md`: 데이터 수집·검산 파이프라인, 실증 시장 분포(N=170), 심층 검증 패널(N=14), 결정론적 AI 루브릭(0~100점) 명세서
  - `scripts/render_v3.py`: Excalidraw 스타일 고해상도 PNG + `.excalidraw` 범용 렌더러
  - `data/market_calibration_150plus.csv`: `지구 온라인` 제외 170종목 캘리브레이션 데이터셋
- **주요 반영 엣지케이스**: ETF NAV 괴리율 채점, 기금 신용도 A~E 분리 표기, 후원 단계 보너스, 신규 상장 0~1일차 `N/A` 처리, 다수 재량펀드 축약 표기, 주총 인정 대주주 및 공시 건수 반영, 표준 면책 문구 고정
