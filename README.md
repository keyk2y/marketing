# 마케팅 보고

주차별 업체 플레이스 순위 캡처를 모아 보고, 저장하거나 카카오톡으로 공유하는 앱이에요. 홈 화면에 앱으로 설치할 수 있어요.

## GitHub Pages로 올리기
1. GitHub에서 새 저장소를 만들고 이 폴더 안의 파일을 모두 올려요.
2. 저장소 **Settings → Pages**에서 Source를 `Deploy from a branch`, 브랜치 `main` / 폴더 `/ (root)`로 저장해요.
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 주소로 열려요.

## 새 주차 추가하기
1. `reports/` 아래에 `YYYY-MM-wN` 폴더를 만들고(예: `2026-12-w3`) 캡처를 `1.png`, `2.png` … 로 넣어요.
2. `reports.json` 맨 앞에 항목을 하나 추가해요:

```json
{
  "id": "2026-12-w3",
  "title": "2026년 12월 3주차",
  "date": "2026-12-17",
  "items": [
    { "name": "갈마동김한돈", "file": "1.png" }
  ]
}
```

## 파일
- `index.html` 앱 화면 (설치 안내 창 포함)
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` 앱 설치용
- `reports.json` 주차 목록
- `reports/` 주차별 캡처 이미지
