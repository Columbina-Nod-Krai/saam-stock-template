#!/usr/bin/env python3
"""
사암증권 (372.ro) 종목분석 카드 범용 렌더러 v3
- 입력: JSON 설정 파일 (--config) 또는 기본 내장 템플릿 (--template)
- 출력: <out_prefix>.png (고해상도 Excalidraw 스타일 PNG) + <out_prefix>.excalidraw (편집 가능 원본)
- 필수 의존성: matplotlib, numpy (한국어 폰트: Noto Sans CJK KR 권장)
"""
import argparse
import json
import os
import random
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import matplotlib.patches as patches
from matplotlib import font_manager
import numpy as np

DISCLAIMER_TEXT = (
    "출처: 372.ro 한국어(KRW) 비로그인 스냅샷 | 본 자료는 정보 제공 목적의 참고 자료이며, "
    "투자 판단에 따른 책임은 전적으로 투자자 본인에게 있습니다. 과거 성과가 미래 수익을 보장하지 않으며, "
    "특정 종목의 매수·매도를 권유하지 않습니다."
)

def load_korean_fonts():
    candidates_reg = [
        "/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc",
        "/usr/share/fonts/truetype/noto/NotoSansCJK-Regular.ttc",
    ]
    candidates_bold = [
        "/usr/share/fonts/opentype/noto/NotoSansCJK-Bold.ttc",
        "/usr/share/fonts/truetype/noto/NotoSansCJK-Bold.ttc",
    ]
    f_reg = next((p for p in candidates_reg if os.path.exists(p)), None)
    f_bold = next((p for p in candidates_bold if os.path.exists(p)), None)
    if f_reg and f_bold:
        font_manager.fontManager.addfont(f_reg)
        font_manager.fontManager.addfont(f_bold)
        return font_manager.FontProperties(fname=f_reg), font_manager.FontProperties(fname=f_bold)
    return font_manager.FontProperties(), font_manager.FontProperties(weight="bold")

def wobble_rect(ax, x, y, w, h, facecolor, edgecolor, lw=2.3, r=12, seed=1, z=2):
    rng = np.random.default_rng(seed)
    pts = []
    segs = 18
    for t in np.linspace(x + r, x + w - r, segs):
        pts.append((t, y + rng.normal(0, 0.72)))
    for a in np.linspace(-np.pi/2, 0, 8):
        pts.append((x + w - r + r*np.cos(a), y + r + r*np.sin(a)))
    for t in np.linspace(y + r, y + h - r, segs):
        pts.append((x + w + rng.normal(0, 0.72), t))
    for a in np.linspace(0, np.pi/2, 8):
        pts.append((x + w - r + r*np.cos(a), y + h - r + r*np.sin(a)))
    for t in np.linspace(x + w - r, x + r, segs):
        pts.append((t, y + h + rng.normal(0, 0.72)))
    for a in np.linspace(np.pi/2, np.pi, 8):
        pts.append((x + r + r*np.cos(a), y + h - r + r*np.sin(a)))
    for t in np.linspace(y + h - r, y + r, segs):
        pts.append((x + rng.normal(0, 0.72), t))
    for a in np.linspace(np.pi, 3*np.pi/2, 8):
        pts.append((x + r + r*np.cos(a), y + r + r*np.sin(a)))

    shadow = patches.Polygon([(px + 3, py + 4) for px, py in pts], closed=True,
                             facecolor="#000000", alpha=0.045, edgecolor="none", zorder=z-1)
    ax.add_patch(shadow)
    poly = patches.Polygon(pts, closed=True, facecolor=facecolor, edgecolor=edgecolor,
                           linewidth=lw, joinstyle="round", capstyle="round", zorder=z)
    ax.add_patch(poly)

def draw_arrow(ax, x1, y1, x2, y2, color="#495057", lw=2.3):
    ax.annotate("", xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle="-|>,head_length=0.65,head_width=0.38",
                                color=color, lw=lw, shrinkA=0, shrinkB=0),
                zorder=5)

def render_png(cfg, out_path):
    fm_reg, fm_bold = load_korean_fonts()
    fig, ax = plt.subplots(figsize=(16, 9.6), dpi=190)
    fig.patch.set_facecolor("#ffffff")
    ax.set_facecolor("#ffffff")
    ax.set_xlim(0, 1600)
    ax.set_ylim(960, 0)
    ax.axis("off")

    gx = np.arange(20, 1600, 32)
    gy = np.arange(20, 960, 32)
    GXX, GYY = np.meshgrid(gx, gy)
    ax.scatter(GXX, GYY, s=1.1, color="#dee2e6", zorder=0)

    # Header
    wobble_rect(ax, 36, 26, 1528, 98, "#f1f3f5", "#343a40", lw=2.6, r=14, seed=10)
    ax.text(64, 58, cfg["title"], fontproperties=fm_bold, fontsize=22, color="#1864ab", va="center")
    ax.text(64, 96, cfg["subtitle"], fontproperties=fm_reg, fontsize=10.8, color="#495057", va="center")

    # Status Pill Badge
    wobble_rect(ax, 1286, 46, 248, 56, cfg.get("badge_bg", "#e7f5ff"), cfg.get("badge_fg", "#1971c2"), lw=2.2, r=20, seed=11, z=4)
    ax.text(1410, 74, cfg["badge_text"], fontproperties=fm_bold, fontsize=10.8,
            color=cfg.get("badge_fg", "#1971c2"), ha="center", va="center", zorder=6)

    # Row 1: 4 Pillars
    xs = [36, 426, 816, 1206]
    styles = [
        ("#e7f5ff", "#1971c2", 101),
        ("#ebfbee", "#2f9e44", 102),
        ("#fff9db", "#e67700", 103),
        ("#f3f0ff", "#7048e8", 104),
    ]
    for i, pillar in enumerate(cfg["pillars"]):
        x = xs[i]
        bg, stroke, seed = styles[i]
        wobble_rect(ax, x, 152, 358, 320, bg, stroke, lw=2.3, r=12, seed=seed)
        ax.plot([x + 18, x + 340], [204, 204], color=stroke, lw=1.4, alpha=0.35, zorder=3)
        ax.text(x + 20, 183, pillar["title"], fontproperties=fm_bold, fontsize=13.0, color=stroke, va="center", zorder=4)
        yy = 234
        for row in pillar["rows"]:
            label, val, is_bold = row[0], row[1], bool(row[2])
            ax.text(x + 20, yy, label, fontproperties=fm_bold if is_bold else fm_reg,
                    fontsize=9.5, color="#495057", va="center", zorder=4)
            ax.text(x + 116, yy, val, fontproperties=fm_bold if is_bold else fm_reg,
                    fontsize=9.5, color="#111111" if is_bold else "#212529", va="center", zorder=4)
            yy += 34

    draw_arrow(ax, 394, 312, 426, 312, "#1971c2")
    draw_arrow(ax, 784, 312, 816, 312, "#2f9e44")
    draw_arrow(ax, 1174, 312, 1206, 312, "#e67700")

    # Row 2 Left: Flexible Snapshot / Peer Panel
    wobble_rect(ax, 36, 510, 748, 366, "#f8f9fa", "#495057", lw=2.3, r=12, seed=201)
    ax.plot([56, 764], [562, 562], color="#495057", lw=1.3, alpha=0.3, zorder=3)
    ax.text(58, 538, cfg["left_title"], fontproperties=fm_bold, fontsize=13.0, color="#212529", va="center", zorder=4)

    ax.text(58, 586, cfg["left_col1"], fontproperties=fm_bold, fontsize=9.5, color="#495057")
    ax.text(230, 586, cfg["left_col2"], fontproperties=fm_bold, fontsize=9.5, color="#495057")
    ax.text(390, 586, cfg["left_col3"], fontproperties=fm_bold, fontsize=9.5, color="#495057")
    ax.text(650, 586, cfg["left_col4"], fontproperties=fm_bold, fontsize=9.5, color="#495057")

    yy = 622
    for row in cfg["left_rows"]:
        label, value_txt, bar_frac, bar_txt, note, bcolor, highlight = row
        if highlight:
            wobble_rect(ax, 50, yy - 18, 720, 38, "#e7f5ff", "#1971c2", lw=1.6, r=8, seed=205, z=3)
        ax.text(58, yy, label, fontproperties=fm_bold if highlight else fm_reg,
                fontsize=9.7, color="#1864ab" if highlight else "#212529", va="center", zorder=4)
        ax.text(230, yy, value_txt, fontproperties=fm_bold if highlight else fm_reg,
                fontsize=9.7, color="#1864ab" if highlight else "#212529", va="center", zorder=4)
        bar_w = max(12, min(1.0, float(bar_frac)) * 175)
        bar_rect = patches.FancyBboxPatch((390, yy - 9), bar_w, 18,
                                          boxstyle="round,pad=0,rounding_size=4",
                                          facecolor=bcolor, edgecolor="none", zorder=4)
        ax.add_patch(bar_rect)
        ax.text(390 + bar_w + 8, yy, bar_txt, fontproperties=fm_bold if highlight else fm_reg,
                fontsize=9.3, color="#1864ab" if highlight else "#212529", va="center", zorder=4)
        ax.text(650, yy, note, fontproperties=fm_bold if highlight else fm_reg,
                fontsize=9.4, color="#1864ab" if highlight else "#495057", va="center", zorder=4)
        yy += 44

    ax.text(58, 845, cfg["left_insight"], fontproperties=fm_bold, fontsize=9.0, color="#1864ab", va="center", zorder=4)

    # Row 2 Right: Rating / Target + Position + Bull/Bear
    wobble_rect(ax, 816, 510, 748, 366, "#fff5f5", "#e03131", lw=2.3, r=12, seed=301)
    ax.plot([836, 1544], [562, 562], color="#e03131", lw=1.3, alpha=0.3, zorder=3)
    ax.text(838, 538, "6. 목표가 · AI점수 · 투자의견 & 리스크 체크",
            fontproperties=fm_bold, fontsize=13.0, color="#c92a2a", va="center", zorder=4)

    wobble_rect(ax, 838, 578, 336, 98, cfg.get("target_bg", "#eef2ff"), cfg.get("target_fg", "#364fc7"), lw=1.9, r=10, seed=302, z=3)
    ax.text(856, 603, cfg["target_tag"], fontproperties=fm_bold, fontsize=9.1, color=cfg.get("target_fg", "#364fc7"), zorder=4)
    ax.text(856, 636, cfg["target_main"], fontproperties=fm_bold, fontsize=12.4, color=cfg.get("target_fg", "#364fc7"), zorder=4)
    ax.text(856, 661, cfg["target_sub"], fontproperties=fm_reg, fontsize=8.8, color="#495057", zorder=4)

    wobble_rect(ax, 1196, 578, 346, 98, "#fff4e6", "#d9480f", lw=1.9, r=10, seed=303, z=3)
    ax.text(1214, 603, cfg["pos_tag"], fontproperties=fm_reg, fontsize=9.1, color="#d9480f", zorder=4)
    ax.text(1214, 635, cfg["pos_main"], fontproperties=fm_bold, fontsize=12.4, color="#d9480f", zorder=4)
    ax.text(1214, 661, cfg["pos_sub"], fontproperties=fm_reg, fontsize=8.8, color="#d9480f", zorder=4)

    wobble_rect(ax, 838, 694, 336, 160, "#ebfbee", "#2f9e44", lw=1.6, r=10, seed=304, z=3)
    ax.text(856, 718, "▲ 핵심 상승 동력 (Bull Case)", fontproperties=fm_bold, fontsize=10.6, color="#2b8a3e", zorder=4)
    by = 746
    for line in cfg["bull"][:5]:
        ax.text(856, by, line, fontproperties=fm_reg, fontsize=9.0, color="#212529", zorder=4)
        by += 22

    wobble_rect(ax, 1196, 694, 346, 160, "#ffe3e3", "#e03131", lw=1.6, r=10, seed=305, z=3)
    ax.text(1214, 718, "▼ 핵심 리스크 (Bear Case)", fontproperties=fm_bold, fontsize=10.6, color="#c92a2a", zorder=4)
    ry = 746
    for line in cfg["bear"][:5]:
        ax.text(1214, ry, line, fontproperties=fm_reg, fontsize=9.0, color="#212529", zorder=4)
        ry += 22

    draw_arrow(ax, 410, 472, 410, 510, "#495057", lw=2.2)
    draw_arrow(ax, 1190, 472, 1190, 510, "#c92a2a", lw=2.2)

    # Required Securities-Firm Disclaimer Footer (v3)
    ax.text(36, 916, cfg.get("footer_left", DISCLAIMER_TEXT),
            fontproperties=fm_reg, fontsize=8.0, color="#868e96", va="center")
    ax.text(1564, 916, cfg.get("footer_right", "사암증권(372.ro) 템플릿 v3"),
            fontproperties=fm_bold, fontsize=9.2, color="#1864ab", ha="right", va="center")

    plt.tight_layout(pad=0.1)
    fig.savefig(out_path, dpi=190, facecolor="#ffffff", bbox_inches="tight")
    plt.close(fig)

def render_excalidraw(cfg, out_path):
    random.seed(103)
    elements = []
    cid = 1
    def nid(p="el"):
        nonlocal cid
        v = f"{p}_{cid}"
        cid += 1
        return v
    def rect(x, y, w, h, bg, stroke, sw=2, roundness=3):
        elements.append({
            "id": nid("rect"), "type": "rectangle",
            "x": x, "y": y, "width": w, "height": h, "angle": 0,
            "strokeColor": stroke, "backgroundColor": bg, "fillStyle": "solid",
            "strokeWidth": sw, "strokeStyle": "solid", "roughness": 1, "opacity": 100,
            "groupIds": [], "frameId": None, "roundness": {"type": roundness},
            "seed": random.randint(1, 999999), "version": 1, "versionNonce": random.randint(1, 999999),
            "isDeleted": False, "boundElements": None, "updated": 1766773000000,
            "link": None, "locked": False
        })
    def txt(x, y, text, size=14, color="#1e1e1e", w=None):
        lines = text.split("\n")
        est_w = w if w is not None else max(len(l) for l in lines) * size * 0.85
        est_h = len(lines) * size * 1.35
        elements.append({
            "id": nid("txt"), "type": "text",
            "x": x, "y": y, "width": est_w, "height": est_h, "angle": 0,
            "strokeColor": color, "backgroundColor": "transparent", "fillStyle": "solid",
            "strokeWidth": 1, "strokeStyle": "solid", "roughness": 1, "opacity": 100,
            "groupIds": [], "frameId": None, "roundness": None,
            "seed": random.randint(1, 999999), "version": 1, "versionNonce": random.randint(1, 999999),
            "isDeleted": False, "boundElements": None, "updated": 1766773000000,
            "link": None, "locked": False, "text": text, "fontSize": size, "fontFamily": 1,
            "textAlign": "left", "verticalAlign": "top", "baseline": int(size * 0.9),
            "containerId": None, "originalText": text, "lineHeight": 1.35
        })
    def arr(x1, y1, x2, y2, stroke="#495057", sw=2):
        elements.append({
            "id": nid("arr"), "type": "arrow",
            "x": x1, "y": y1, "width": x2 - x1, "height": y2 - y1, "angle": 0,
            "strokeColor": stroke, "backgroundColor": "transparent", "fillStyle": "solid",
            "strokeWidth": sw, "strokeStyle": "solid", "roughness": 1, "opacity": 100,
            "groupIds": [], "frameId": None, "roundness": {"type": 2},
            "seed": random.randint(1, 999999), "version": 1, "versionNonce": random.randint(1, 999999),
            "isDeleted": False, "boundElements": None, "updated": 1766773000000,
            "link": None, "locked": False, "points": [[0, 0], [x2 - x1, y2 - y1]],
            "lastCommittedPoint": None, "startBinding": None, "endBinding": None,
            "startArrowhead": None, "endArrowhead": "arrow"
        })

    rect(40, 30, 1520, 95, "#f1f3f5", "#343a40", sw=2.5)
    txt(70, 46, cfg["title"], size=26, color="#1864ab", w=1000)
    txt(70, 88, cfg["subtitle"], size=14, color="#495057", w=1180)
    rect(1286, 48, 248, 56, cfg.get("badge_bg", "#e7f5ff"), cfg.get("badge_fg", "#1971c2"), sw=2)
    txt(1310, 66, cfg["badge_text"], size=15, color=cfg.get("badge_fg", "#1971c2"), w=200)

    xs = [40, 428, 816, 1204]
    styles = [("#e7f5ff", "#1971c2"), ("#ebfbee", "#2f9e44"), ("#fff9db", "#f08c00"), ("#f3f0ff", "#7048e8")]
    for i, pillar in enumerate(cfg["pillars"]):
        x = xs[i]
        bg, st = styles[i]
        rect(x, 155, 355, 310, bg, st, sw=2.2)
        txt(x + 18, 173, pillar["title"], size=17, color=st, w=320)
        body = "\n".join([f"{r[0]}: {r[1]}" for r in pillar["rows"]])
        txt(x + 18, 214, body, size=13, color="#212529", w=320)

    arr(395, 310, 428, 310, "#1971c2", 2.2)
    arr(783, 310, 816, 310, "#2f9e44", 2.2)
    arr(1171, 310, 1204, 310, "#f08c00", 2.2)

    rect(40, 505, 743, 355, "#f8f9fa", "#495057", sw=2.2)
    txt(62, 523, cfg["left_title"], size=17, color="#212529", w=700)
    left_body = "\n".join([f"{'★ ' if r[6] else '• '}{r[0]} | {r[1]} | {r[3]} | {r[4]}" for r in cfg["left_rows"]])
    left_body += f"\n\n{cfg['left_insight']}"
    txt(62, 566, left_body, size=13, color="#343a40", w=700)

    rect(816, 505, 744, 355, "#fff5f5", "#e03131", sw=2.2)
    txt(838, 523, "6. 목표가 · AI점수 · 투자의견 & 리스크 체크", size=17, color="#c92a2a", w=700)
    right_body = (
        f"[{cfg['target_tag']}] {cfg['target_main']} ({cfg['target_sub']})\n"
        f"[{cfg['pos_tag']}] {cfg['pos_main']} ({cfg['pos_sub']})\n\n"
        "▲ Bull Case\n" + "\n".join(cfg["bull"][:5]) + "\n\n"
        "▼ Bear Case\n" + "\n".join(cfg["bear"][:5])
    )
    txt(838, 564, right_body, size=12.5, color="#212529", w=700)

    arr(411, 465, 411, 505, "#495057", 2)
    arr(1188, 465, 1188, 505, "#c92a2a", 2)

    # Disclaimer footer in v3 Excalidraw JSON
    txt(40, 886, cfg.get("footer_left", DISCLAIMER_TEXT), size=10.5, color="#868e96", w=1320)
    txt(1380, 886, cfg.get("footer_right", "사암증권(372.ro) v3"), size=11, color="#1864ab", w=180)

    with open(out_path, "w", encoding="utf-8") as f:
        json.dump({"type": "excalidraw", "version": 2, "source": "https://excalidraw.com",
                   "elements": elements, "appState": {"gridSize": None, "viewBackgroundColor": "#ffffff"},
                   "files": {}}, f, ensure_ascii=False, indent=2)

DEFAULT_TEMPLATE_V3 = {
    "title": "[종목명] (372.ro/[ID]) 종목 분석 카드",
    "subtitle": "기준: [YYYY-MM-DD HH:MM] KST  |  카테고리: [작품명 · 지구 온라인 제외]  |  상장일: [YYYY.MM.DD]  |  한국어·KRW",
    "badge_bg": "#e7f5ff", "badge_fg": "#1971c2", "badge_text": "[상태 배지 / 급등·하락 보호]",
    "pillars": [
        {"title": "1. 시세 · 밸류에이션", "rows": [
            ("현재가", "[현재가]원 (1D [±X]%)", True),
            ("기간 변동", "1W [±X]% · 1M [±X%/N/A]", False),
            ("장기 변동", "3M [±X%/N/A] (신규 N/A)", False),
            ("관측 고/저", "[고가] / [저가] (90일·상장후)", False),
            ("시총/발행", "[시총]원 ([N]주) ※검산", True),
            ("장부가/PBR", "BPS [BPS]원 · PBR [X]배", False),
            ("신용/계좌", "신용 [등급] · 계좌 [N]개", False),
        ]},
        {"title": "2. 수급 · 신용잔고", "rows": [
            ("24h 개인", "[±N]주 순매수", True),
            ("24h 기관", "[±N]주 순매수", False),
            ("24h 발행사", "[±N]주 (물량 증감)", False),
            ("호가 대기", "구매 [N]주 vs 판매 [M]주", False),
            ("최근 거래대금", "[금액]원 ([±X]%)", False),
            ("2배 롱 잔고", "[N]주 ([X]%)", False),
            ("공매도 잔고", "[N]주 ([X]% / 한도 [Y]%)", True),
        ]},
        {"title": "3. 공동기금 · 배당 · 투표", "rows": [
            ("누적 기금", "[기금잔액]원 ([등급])", True),
            ("일일 적립", "≈[일일적립]원", True),
            ("적립 산식", "[기본]×[배수](×[서약/없음])", False),
            ("1M 환급률", "[X]% (상위 [Y]%)", False),
            ("직전 배당", "[날짜] [금액]원 ([유형])", False),
            ("배당 빈도", "최근 30일 [N]건 지급", False),
            ("투표/공지", "[진행중 투표·공지 또는 없음]", False),
        ]},
        {"title": "4. 대주주 락업 · 재량펀드", "rows": [
            ("대주주(5%+)", "총 [M]명 (락업 공시 [K]명)", True),
            ("주주/공시 1", "[원문닉네임] ([%]/[N]주)", False),
            ("주주/공시 2", "[원문닉네임] ([%]/[N]주)", False),
            ("주주/공시 3", "[원문닉네임 또는 생략]", False),
            ("락업 요약", "[만료일 / 전원 락업 0건]", False),
            ("기금 신용도", "[등급] · [최상위/상위/보통]", False),
            ("재량펀드", "[펀드명 N주 / 다수 / 없음]", True),
        ]},
    ],
    "left_title": "5. 핵심 지표 스냅샷 / [카테고리명] 상대 비교 (170종목 분위수 기준)",
    "left_col1": "지표 / 비교 종목", "left_col2": "현재 수치", "left_col3": "상대 수준 게이지 (p10~p90)", "left_col4": "순위 / 비고",
    "left_rows": [
        ("[비교종목/지표 1]", "[수치]", 0.85, "[값]", "[비고]", "#adb5bd", False),
        ("[비교종목/지표 2]", "[수치]", 0.65, "[값]", "[비고]", "#74c0fc", False),
        ("[비교종목/지표 3]", "[수치]", 0.50, "[값]", "[비고]", "#74c0fc", False),
        ("[비교종목/지표 4]", "[수치]", 0.35, "[값]", "[비고]", "#74c0fc", False),
        ("★ [분석 종목]", "[수치]", 0.25, "[핵심값]", "[순위]", "#1971c2", True),
    ],
    "left_insight": "요약: [170종목 분위수 대비 가격·PBR·환급률·거래량 위치 및 엣지케이스 한 줄 요약]",
    "target_bg": "#eef2ff", "target_fg": "#364fc7",
    "target_tag": "[공식 리포트] 또는 [AI 분석] (0~100점)",
    "target_main": "[의견] / 목표가 [X]원",
    "target_sub": "공식 없을 시 [AI 분석] 점수·근거 필수 표기",
    "pos_tag": "포지션 체크 (보유 / 미보유·관심 선택)",
    "pos_main": "[보유 N주 / 미보유 관망]",
    "pos_sub": "평단 [X]원 · 비중 [Y]% (미보유 시 조건)",
    "bull": [
        "• [강점 1: 락업/수급/거래량]",
        "• [강점 2: 기금/적립/환급률]",
        "• [강점 3: PBR/장부가 대비 매력]",
        "• [강점 4: 재량펀드/기관 유입]",
        "• [강점 5: 투표/배당/커뮤니티]",
    ],
    "bear": [
        "• [리스크 1: 급등·하락 보호 / 과열]",
        "• [리스크 2: 락업 0건·편중·만료]",
        "• [리스크 3: 롱/공매도 청산 압력]",
        "• [리스크 4: 상장 초기 이력 부족]",
        "• [리스크 5: 유동성/비중 편중]",
    ],
    "footer_left": DISCLAIMER_TEXT,
    "footer_right": "투자의견: [공식/AI] [등급]",
}

def main():
    parser = argparse.ArgumentParser(description="사암증권(372.ro) 종목분석 카드 v3 렌더러")
    parser.add_argument("--config", type=str, help="JSON 설정 파일 경로")
    parser.add_argument("--out-prefix", type=str, required=True, help="출력 파일 prefix (예: ./template_v3)")
    parser.add_argument("--template", action="store_true", help="내장 v3 기본 템플릿으로 렌더링")
    args = parser.parse_args()

    if args.template or not args.config:
        cfg = DEFAULT_TEMPLATE_V3
    else:
        with open(args.config, "r", encoding="utf-8") as f:
            cfg = json.load(f)

    png_out = f"{args.out_prefix}_preview.png" if args.template else f"{args.out_prefix}.png"
    exc_out = f"{args.out_prefix}.excalidraw"
    render_png(cfg, png_out)
    render_excalidraw(cfg, exc_out)
    print(f"Generated: {png_out} ({os.path.getsize(png_out):,} bytes)")
    print(f"Generated: {exc_out} ({os.path.getsize(exc_out):,} bytes)")

if __name__ == "__main__":
    main()
