# 사암증권 (372.ro) 종목 분석 템플릿 번들

사암증권(`372.ro`) 종목 분석용 Excalidraw 템플릿, 데이터 수집·검산 명세서, 범용 렌더러, 시장 캘리브레이션 데이터셋을 관리하는 공개 저장소입니다. 현재 최신 버전은 **v3**입니다.

![사암증권 종목 분석 카드 v3 미리보기](https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/templates/template_v3_preview.png)

## 디렉토리 구조

```text
saam-stock-template/
├── README.md
├── CHANGELOG.md
├── templates/
│   ├── template_v3.excalidraw      # 편집 가능한 Excalidraw 원본 템플릿
│   └── template_v3_preview.png     # 고해상도 미리보기 이미지
├── docs/
│   └── spec_and_pipeline_v3.md     # 수집 파이프라인·실증 분포·AI 루브릭 v3 명세서
├── scripts/
│   └── render_v3.py                # JSON 설정 → PNG / Excalidraw 범용 렌더러
└── data/
    └── market_calibration_150plus.csv  # 지구 온라인 제외 170종목 캘리브레이션 데이터
```

## Raw URL (v3 · `main` 브랜치)

- **템플릿 원본**: `https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/templates/template_v3.excalidraw`
- **미리보기 이미지**: `https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/templates/template_v3_preview.png`
- **명세서**: `https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/docs/spec_and_pipeline_v3.md`
- **렌더러**: `https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/scripts/render_v3.py`
- **캘리브레이션 CSV**: `https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/data/market_calibration_150plus.csv`

## 사용법

1. **요구 사항**: Python 3, `matplotlib`, `numpy` (한국어 폰트 `Noto Sans CJK KR` 권장)
2. **렌더링 실행**:
   ```bash
   # 기본 내장 템플릿 미리보기 생성
   python3 scripts/render_v3.py --template --out output_preview

   # 종목별 JSON 설정 파일로 카드 생성
   python3 scripts/render_v3.py --config stock_config.json --out stock_card
   ```
3. **결과물**: `<out>.png`(고해상도 이미지) 및 `<out>.excalidraw`(Excalidraw 편집 원본)가 함께 생성됩니다.

## 버전 관리 정책

- 각 버전의 파일명은 `_v3`, `_v4` 등 접미사를 유지해 기존 Raw URL의 하위 호환성을 보장합니다.
- 추후 업데이트(예: v4) 시 새 버전 파일을 각 폴더(`templates/`, `docs/`, `scripts/`, `data/`)에 추가하고, `README.md`의 최신 버전 링크 및 `CHANGELOG.md`를 갱신합니다.

## 런처 프롬프트 (복사해서 사용)

```text
아래 사암증권(372.ro) 종목분석 v3 번들을 먼저 읽어 기준을 적용한 뒤, 요청한 종목(예: 콜롬비나 60044)을 분석해 카드 PNG와 Excalidraw 원본을 생성해줘.
- 명세서: https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/docs/spec_and_pipeline_v3.md
- 템플릿: https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/templates/template_v3.excalidraw
- 렌더러: https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/scripts/render_v3.py
- 캘리브레이션: https://raw.githubusercontent.com/Columbina-Nod-Krai/saam-stock-template/main/data/market_calibration_150plus.csv
필수 규칙:
1) 372.ro는 비로그인 읽기 전용·한국어/KRW 모드로 접속하고, `지구 온라인` 종목은 완전히 제외한다.
2) 시세·수급·공동기금·대주주·재량펀드와 1D/1W/1M/3M 변동을 정상 수집하고 시총 검산을 수행한다.
3) 공식 리포트가 있으면 [공식 리포트], 없으면 명세서 4절 루브릭(0~100점)으로 [AI 분석]을 표기한다.
4) render_v3.py로 PNG와 .excalidraw 파일을 생성하고, 하단 표준 면책 문구 및 원문 닉네임을 보존한다.
```

---

출처: 372.ro 한국어(KRW) 비로그인 스냅샷 | 본 자료는 정보 제공 목적의 참고 자료이며, 투자 판단에 따른 책임은 전적으로 투자자 본인에게 있습니다. 과거 성과가 미래 수익을 보장하지 않으며, 특정 종목의 매수·매도를 권유하지 않습니다.
