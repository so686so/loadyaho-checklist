# Loadyaho progress checklist

Inflation RPG **로드야호(Loadyaho) 모드** 진행 체크리스트 웹 페이지입니다.

**▶ 페이지 바로 열기: https://so686so.github.io/loadyaho-checklist/**

- 메인 단계 290개, 파밍 아이템 맥스 중복, 장비 교체·제작·세팅 체크
- 가이드 문장 클릭 시 영어 ↔ 한글 전환
- 아이템 도감: 무기 · 방어구 · 액세서리 · 제작(Mix)
- Route 패널: 이번 판 사냥 계획(필드별 턴 수, 요구 DEF/HP)
- 진행도는 브라우저에 자동 저장되며, 상단 바의 설정(톱니바퀴)에서 파일·텍스트로 내보내기/가져오기 가능

## 원본 자료

진행 데이터는 Wolfret이 작성한 커뮤니티 가이드 엑셀(*Loadyaho Full Guide*, 2024년 2월, 패치 1.3.61000 기준)을 옮긴 것입니다. 원작자가 세이브를 잃은 뒤 추정으로 작성한 후반 구간은 페이지에 "추정치"로 표시되어 있습니다.

## 파일

| 파일 | 내용 |
| --- | --- |
| `index.html` | 페이지 전체 (HTML·CSS·JS) |
| `data.json` | 진행 단계와 세부 지시, 한글 번역 |
| `items.json` | 무기·방어구·액세서리 목록 |
| `mix.json` | 제작(Mix) 레시피 |

로컬에서 보려면 폴더에서 `python -m http.server` 실행 후 http://localhost:8000 을 여세요 (`file://`로 직접 열면 JSON을 불러오지 못합니다).
