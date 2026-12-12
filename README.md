# 친구·인간관계 논쟁 (relation-debate)

친구·지인 사이에서 의견이 갈리는 상황 90개를 카드로 보여 주는 무료 찬반 토론 웹앱입니다.

- 주소: https://relation-debate.pages.dev
- 5개 갈래: 예의·경조사 / 손님·집들이 / 선물·생일 / 선 긋기 / 의리·관계
- 기능: 중복 없는 셔플 큐, 이전·다음, 기기 안에서만 집계되는 양쪽 투표, `?q=ID` 문항 딥링크, `?f=갈래` 필터 딥링크, 공유
- 저장: `localStorage`의 `ap_relation_debate_v1` 키만 사용 (서버 없음)
- 구성: `index.html`, `data.js`(문항), `app.js`(공통 엔진), `styles.css`, `privacy/`, `terms/`, `ads.txt`, `robots.txt`, `sitemap.xml`, `og.png`

## 배포

Cloudflare Pages(앱팩 공용 계정)에 정적 파일을 그대로 올리는 방식입니다. 빌드 단계는 없습니다.

문항을 고칠 때는 `data.js`의 `items`만 수정하고, `node -e`로 JSON 파싱이 되는지 확인한 뒤 다시 업로드합니다.
