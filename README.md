# 피그몽 숙소 예약 링크 허브 (`piggmond-stay`)

피그몽(`@sunipp07`)이 고른 숨은 숙소의 제휴 예약 링크를 한 화면에 모아 보여주는 정적 허브 페이지입니다.

- 서비스 URL: https://byeongcheol2112-ops.github.io/piggmond-stay/ — 스레드·인스타·틱톡 프로필 링크에서 바로 오는 **직행 허브 첫 화면**(컴팩트 헤더 + 번호·지역 즉시 검색 + ✨ 오늘의 숙소(오늘 피드에 올린 최신 1곳 고정) + 🎲 추천 숙소(기존 숙소가 7.5초마다 랜덤 자동 전환 + ↻ 다른 곳) + 전체 33곳 번호 칩·3열 그리드)
- 특정 숙소: https://byeongcheol2112-ops.github.io/piggmond-stay/?id=28 — 인스타 자동 DM 1~14번의 메인 버튼이 여는 화면(버튼 순서·제휴 URL 규칙은 그대로)
- 숙소 데이터: [`stays.json`](stays.json) — `stays[]` 항목의 `links[]`에 플랫폼(`nol` · `yeogi` · `coupang` · `myrealtrip`)과 제휴 URL을 넣으면 해당 버튼이 자동으로 표시됩니다.
- 숙소 소개 영상: `stays[]` 항목에 `"video": "assets/reels/NN.mp4"`(선택 `"introStart": 초`)를 넣으면 **상세 화면(`?id=NN`)에서만** 동작합니다(22~33번 12곳). 들어오면 `introStart`(없으면 0초)부터 **4.2초 음소거로 스쳐가기**(우하단 `건너뛰기`, 영상 탭으로도 건너뛰기) → **0.7초 페이드로 원본 사진** → 영상 일시정지. 사진 우하단 **`▶ 영상 다시 보기`**를 누르면 **0초부터 소리 켜고 전체 나레이션 재생**(`🔇 음소거` / `✕ 사진으로`), 끝나면 다시 사진으로 돌아갑니다. 목록 화면에는 영상 태그·요청이 없습니다.
- 버튼 순서는 항상 **NOL → 여기어때 → 쿠팡트래블 → 마이리얼트립**이며, 링크가 없는 플랫폼은 표시하지 않습니다.

## 새 숙소 추가 방법

1. `img/NN.jpg` (720×720) 대표 사진을 넣습니다.
2. `stays.json`의 `stays` 배열에 아래 형태로 항목을 추가합니다.

```json
{
  "id": 29,
  "no": "29",
  "title": "29. 지역 숙소명",
  "name": "숙소명",
  "region": "시·도 지역",
  "hook": "한 줄 핵심 매력",
  "image": "img/29.jpg",
  "search": "검색용 키워드 별칭",
  "links": [
    { "platform": "myrealtrip", "url": "https://myrealt.rip/..." }
  ]
}
```

3. 커밋 후 `main`과 `gh-pages` 브랜치에 함께 push하면 GitHub Pages에 바로 반영됩니다.
   (GitHub Pages 게시 소스가 `gh-pages` 브랜치로 설정되어 있어 `gh-pages`도 `main`과 같은 내용으로 맞춰 둡니다: `git push origin main main:gh-pages`)

## 안내

쿠팡 파트너스, 마이리얼트립, 여기어때, NOL mate 활동의 일환으로 일정 수수료를 제공받습니다.
