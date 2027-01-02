# 생활꿀템zip — 만원대 생활꿀템 링크 모음

인스타그램 `kkultip_lifetip` · 유튜브 `@lifetip_zip` 프로필/설명 링크용 사이트.

- 공개 주소: **https://kkulzip.github.io/kkultip/**
- 저장소: https://github.com/kkulzip/kkultip (public) — 2026-11-29 확인, origin도 kkulzip/kkultip
- 원본 파일: `downloads/kkultip-site/index.html` (2026-11-29 초기 버전) — 이후 수정본은 **이 폴더의 index.html이 최신**이므로 그대로 덮어쓰지 말 것(2026-12-01 가격 제거·카톡 배너 반영)

## 배포 방식
- GitHub Pages가 **`gh-pages` 브랜치 루트**를 배포합니다(2026-11-28, public 저장소에 gh-pages 브랜치를 처음 올리면 Pages가 자동 생성됨).
- Pickle의 GitHub 연결에는 Pages 설정 변경 권한이 없어서 API로는 켤 수 없었습니다. 설정을 바꾸지 않는 한 **`main`에만 푸시하면 사이트에 반영되지 않습니다.**
- 수정 후 배포: `git add -A && git commit -m "..." && git push origin main && git push origin main:gh-pages`

## 사이트 구성 (2026-12-22)
- 상단 탭: **`📦 전체 꿀템`**(기존 170종 에피소드별 목록·검색·편수 필터) / **`🔥 특가 핫딜`**
- `특가 핫딜` 탭: 쿠팡파트너스 대가성 문구, `⚠️ 용량·수량 확인!` 주의 배너, 플랫폼 필터(전체 / 🔴 쿠팡 / 🟢 네이버 / 🔵 기타), `🔥 역대급 할인 TOP`·`⚡ 실시간 특가 피드` 섹션, `📲 홈 화면에 추가` 안내 모달.
- 특가 데이터는 **`deals.json`** 한 파일만 편집하면 됩니다. 필드·규칙·예시는 **`deals.README.md`** 참고. (현재는 비어 있어 “특가 핫딜을 준비하고 있어요” 카드가 보임 — 가짜 가격·할인율 금지)
- `deals.json`을 수정한 뒤에도 위와 같이 `main`·`gh-pages` 두 브랜치에 푸시해야 반영됩니다.
- 참고: `index.html`의 `전체 꿀템` 탭 개수 뱃지와 “기존 N종 꿀템 모아 보기” 문구는 JS가 카드 수를 세어 자동 표시합니다. 새 편을 추가할 때 `전체 170` 칩과 README 표만 갱신하면 됩니다.

## 수록 상품 (233종, 2027-01-02 20:30 기준)
| 편 | 순위 | 상품 | 참고 가격 (내부 기록용 · 사이트 표시 금지) | 쿠팡 링크 |
|---|---|---|---|---|
| 101편 | 1위 | 냉동용 지퍼백 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%83%89%EB%8F%99%EC%9A%A9%20%EC%A7%80%ED%8D%BC%EB%B0%B1 |
| 100편 | 1위 | 고무 털제거 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B3%A0%EB%AC%B4+%ED%84%B8%EC%A0%9C%EA%B1%B0+%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 100편 | 2위 | 청소기 털제거 노즐 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B2%AD%EC%86%8C%EA%B8%B0+%ED%84%B8%EC%A0%9C%EA%B1%B0+%EB%85%B8%EC%A6%90 |
| 100편 | 3위 | 점착 돌돌이 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%A0%90%EC%B0%A9+%EB%8F%8C%EB%8F%8C%EC%9D%B4 |
| 99편 | 1위 | 타이머 전기요 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%83%80%EC%9D%B4%EB%A8%B8+%EC%A0%84%EA%B8%B0%EC%9A%94 |
| 99편 | 2위 | 온수매트 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%98%A8%EC%88%98%EB%A7%A4%ED%8A%B8 |
| 99편 | 3위 | 극세사 담요 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B7%B9%EC%84%B8%EC%82%AC+%EB%8B%B4%EC%9A%94 |
| 98편 | 1위 | 다목적 키친 수세미 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%8B%A4%EB%AA%A9%EC%A0%81+%ED%82%A4%EC%B9%9C+%EC%88%98%EC%84%B8%EB%AF%B8 |
| 97편 | 1위 | 가습기 세정제(구연산) | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?component=&q=%EA%B0%80%EC%8A%B5%EA%B8%B0+%EC%84%B8%EC%A0%95%EC%A0%9C+%EA%B5%AC%EC%97%B0%EC%82%B0 |
| 96편 | 1위 | 가습기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B0%80%EC%8A%B5%EA%B8%B0 |
| 96편 | 2위 | 정전기 방지 스프레이 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%A0%95%EC%A0%84%EA%B8%B0+%EB%B0%A9%EC%A7%80+%EC%8A%A4%ED%94%84%EB%A0%88%EC%9D%B4 |
| 96편 | 3위 | 섬유유연제 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%84%AC%EC%9C%A0%EC%9C%A0%EC%97%B0%EC%A0%9C |
| 95편 | 1위 | 식단 측정 줄자 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8B%9D%EB%8B%A8+%EC%B8%A1%EC%A0%95+%EC%A4%84%EC%9E%90 |
| 95편 | 2위 | 체지방 측정계 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B2%B4%EC%A7%80%EB%B0%A9+%EC%B8%A1%EC%A0%95%EA%B3%84 |
| 95편 | 3위 | 디지털 체중계 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%94%94%EC%A7%80%ED%84%B8+%EC%B2%B4%EC%A4%91%EA%B3%84 |
| 94편 | 1위 | 신발장 정리대 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8B%A0%EB%B0%9C%EC%9E%A5+%EC%A0%95%EB%A6%AC%EB%8C%80 |
| 94편 | 2위 | 현관 접이식 벤치 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%98%84%EA%B4%80+%EC%A0%91%EC%9D%B4%EC%8B%9D+%EB%B2%A4%EC%B9%98 |
| 94편 | 3위 | 우산 꽂이 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9A%B0%EC%82%B0+%EA%BD%82%EC%9D%B4 |
| 93편 | 1위 | 의류 압축팩(밸브형) | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9D%98%EB%A5%98+%EC%95%95%EC%B6%95%ED%8C%A9+%EB%B0%B8%EB%B8%8C%ED%98%95 |
| 92편 | 1위 | 세탁조 청소 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%84%B8%ED%83%81%EC%A1%B0+%EC%B2%AD%EC%86%8C+%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 92편 | 2위 | 세탁기 고무패킹 클리너 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%84%B8%ED%83%81%EA%B8%B0+%EA%B3%A0%EB%AC%B4%ED%8C%A8%ED%82%B9+%ED%81%B4%EB%A6%AC%EB%84%88 |
| 92편 | 3위 | 세탁조 클리너 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%84%B8%ED%83%81%EC%A1%B0+%ED%81%B4%EB%A6%AC%EB%84%88 |
| 91편 | 1위 | 고보습 립밤 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B3%A0%EB%B3%B4%EC%8A%B5+%EB%A6%BD%EB%B0%A4 |
| 91편 | 2위 | 립 슬리핑 마스크 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%A6%BD+%EC%8A%AC%EB%A6%AC%ED%95%91+%EB%A7%88%EC%8A%A4%ED%81%AC |
| 91편 | 3위 | 립 스크럽 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%A6%BD+%EC%8A%A4%ED%81%AC%EB%9F%BD |
| 90편 | 1위 | 창문 단열 필름(뽁뽁이) | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B0%BD%EB%AC%B8+%EB%8B%A8%EC%97%B4%ED%95%84%EB%A6%84 |
| 90편 | 2위 | 창틀 문풍지 테이프 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B0%BD%ED%8B%80+%EB%AC%B8%ED%92%8D%EC%A7%80+%ED%85%8C%EC%9D%B4%ED%94%84 |
| 89편 | 1위 | 문 뒤 걸이 수납 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9A%95%EC%8B%A4+%EB%AC%B8+%EB%92%A4+%EC%88%98%EB%82%A9 |
| 89편 | 2위 | 샤워기 걸이 수납 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%83%A4%EC%9B%8C%EA%B8%B0+%EA%B1%B8%EC%9D%B4+%EC%88%98%EB%82%A9 |
| 89편 | 3위 | 코너 선반 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9A%95%EC%8B%A4+%EC%BD%94%EB%84%88+%EC%84%A0%EB%B0%98 |
| 88편 | 1위 | 김서림 방지 클리너 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B9%80%EC%84%9C%EB%A6%BC+%EB%B0%A9%EC%A7%80+%ED%81%B4%EB%A6%AC%EB%84%88 |
| 88편 | 2위 | 겨울용 워셔액 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B2%A8%EC%9A%B8%EC%9A%A9+%EC%9B%8C%EC%85%94%EC%95%A1 |
| 88편 | 3위 | 성에 제거 스크레이퍼 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%84%B1%EC%97%90+%EC%A0%9C%EA%B1%B0+%EC%8A%A4%ED%81%AC%EB%A0%88%EC%9D%B4%ED%8D%BC |
| 87편 | 추천 | 극세사 밀대 청소기 (패드 2장 포함) | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B7%B9%EC%84%B8%EC%82%AC+%EB%B0%80%EB%8C%80+%EC%B2%AD%EC%86%8C%EA%B8%B0 |
| 86편 | 1위 | 순환팬 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%AF%B8%EB%8B%88+%EC%84%9C%ED%81%98%EB%A0%88%EC%9D%B4%ED%84%B0+%EC%88%9C%ED%99%98%ED%8C%AC |
| 86편 | 2위 | 미니 제습기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9B%90%EB%A3%B8+%EB%AF%B8%EB%8B%88+%EC%A0%9C%EC%8A%B5%EA%B8%B0 |
| 86편 | 3위 | 접이식 대형 건조대 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%A0%91%EC%9D%B4%EC%8B%9D+%EB%8C%80%ED%98%95+%EB%B9%A8%EB%9E%98+%EA%B1%B4%EC%A1%B0%EB%8C%80 |
| 85편 | 1위 | 선반용 서랍형 정리함 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%83%89%EC%9E%A5%EA%B3%A0+%EC%84%9C%EB%9E%8D%ED%98%95+%EC%A0%95%EB%A6%AC%ED%95%A8 |
| 85편 | 2위 | 진공 밀봉기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%A7%84%EA%B3%B5+%EB%B0%80%EB%B4%89%EA%B8%B0 |
| 85편 | 3위 | 밀폐용기 정리 트레이 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%B0%80%ED%8F%90%EC%9A%A9%EA%B8%B0+%EC%A0%95%EB%A6%AC+%ED%8A%B8%EB%A0%88%EC%9D%B4 |
| 84편 | 추천 | 전기 손난로 (보조배터리 겸용·온도 표시형) | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%A0%84%EA%B8%B0+%EC%86%90%EB%82%9C%EB%A1%9C+%EB%B3%B4%EC%A1%B0%EB%B0%B0%ED%84%B0%EB%A6%AC |
| 83편 | 1위 | 책상용 멀티 거치대 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B1%85%EC%83%81%EC%9A%A9+%EB%A9%80%ED%8B%B0+%EA%B1%B0%EC%B9%98%EB%8C%80 |
| 83편 | 2위 | 케이블 정리 클립 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%BC%80%EC%9D%B4%EB%B8%94+%EC%A0%95%EB%A6%AC+%ED%81%B4%EB%A6%BD |
| 83편 | 3위 | 모니터 받침대 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%AA%A8%EB%8B%88%ED%84%B0+%EB%B0%9B%EC%B9%A8%EB%8C%80 |
| 82편 | 1위 | 대형 선물 포장지 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%8C%80%ED%98%95+%EC%84%A0%EB%AC%BC+%ED%8F%AC%EC%9E%A5%EC%A7%80 |
| 82편 | 2위 | 리본 테이프 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%A6%AC%EB%B3%B8+%ED%85%8C%EC%9D%B4%ED%94%84 |
| 82편 | 3위 | 포장용 양면 테이프 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%8F%AC%EC%9E%A5%EC%9A%A9+%EC%96%91%EB%A9%B4+%ED%85%8C%EC%9D%B4%ED%94%84 |
| 81편 | 추천 | 미니 목 안마기 (온열) | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%AF%B8%EB%8B%88+%EB%AA%A9+%EC%95%88%EB%A7%88%EA%B8%B0+%EC%98%A8%EC%97%B4 |
| 80편 | 1위 | 눈금 표시 계량컵 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%88%88%EA%B8%88%20%ED%91%9C%EC%8B%9C%20%EA%B3%84%EB%9F%89%EC%BB%B5 |
| 80편 | 2위 | 디지털 주방 저울 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%94%94%EC%A7%80%ED%84%B8%20%EC%A3%BC%EB%B0%A9%20%EC%A0%80%EC%9A%B8 |
| 80편 | 3위 | 오븐 온도계 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%98%A4%EB%B8%90%20%EC%98%A8%EB%8F%84%EA%B3%84 |
| 79편 | 1위 | 건조기 필터 청소 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B1%B4%EC%A1%B0%EA%B8%B0+%ED%95%84%ED%84%B0+%EC%B2%AD%EC%86%8C+%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 79편 | 2위 | 냉장고 뒤 먼지 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%83%89%EC%9E%A5%EA%B3%A0+%EB%92%A4+%EB%A8%BC%EC%A7%80+%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 79편 | 3위 | 공기청정기 필터 청소 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B3%B5%EA%B8%B0%EC%B2%AD%EC%A0%95%EA%B8%B0+%ED%95%84%ED%84%B0+%EC%B2%AD%EC%86%8C+%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 78편 | 추천 | 현관문 열림 경보기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%98%84%EA%B4%80%EB%AC%B8+%EC%97%B4%EB%A6%BC+%EA%B2%BD%EB%B3%B4%EA%B8%B0 |
| 77편 | 1위 | 저항 밴드 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%A0%80%ED%95%AD%20%EB%B0%B4%EB%93%9C |
| 77편 | 2위 | 요가 매트 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9A%94%EA%B0%80%20%EB%A7%A4%ED%8A%B8 |
| 77편 | 3위 | 폼롤러 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%8F%BC%EB%A1%A4%EB%9F%AC |
| 76편 | 1위 | 에어프라이어 세척 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%97%90%EC%96%B4%ED%94%84%EB%9D%BC%EC%9D%B4%EC%96%B4%20%EC%84%B8%EC%B2%99%20%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 76편 | 2위 | 기름때 클리너 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B8%B0%EB%A6%84%EB%96%84%20%ED%81%B4%EB%A6%AC%EB%84%88 |
| 76편 | 3위 | 에어프라이어 전용 라이너 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%97%90%EC%96%B4%ED%94%84%EB%9D%BC%EC%9D%B4%EC%96%B4%20%EC%A0%84%EC%9A%A9%20%EB%9D%BC%EC%9D%B4%EB%84%88 |
| 75편 | 1위 | 변기 냄새 차단제 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%B3%80%EA%B8%B0%20%EB%83%84%EC%83%88%20%EC%B0%A8%EB%8B%A8%EC%A0%9C |
| 75편 | 2위 | 자동 변기 세정제 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9E%90%EB%8F%99%20%EB%B3%80%EA%B8%B0%20%EC%84%B8%EC%A0%95%EC%A0%9C |
| 74편 | 1위 | 침구 청소기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B9%A8%EA%B5%AC%20%EC%B2%AD%EC%86%8C%EA%B8%B0 |
| 74편 | 2위 | 베개 방수 커버 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%B2%A0%EA%B0%9C%20%EB%B0%A9%EC%88%98%20%EC%BB%A4%EB%B2%84 |
| 74편 | 3위 | 침구 먼지 털이 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B9%A8%EA%B5%AC%20%EB%A8%BC%EC%A7%80%20%ED%84%B8%EC%9D%B4%20%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 73편 | 1위 | 반려동물 미끄럼 방지 발바닥 패드 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%B0%98%EB%A0%A4%EB%8F%99%EB%AC%BC%20%EB%AF%B8%EB%81%84%EB%9F%BC%20%EB%B0%A9%EC%A7%80%20%EB%B0%9C%EB%B0%94%EB%8B%A5%20%ED%8C%A8%EB%93%9C |
| 73편 | 2위 | 반려동물 발바닥 보습 밤 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%B0%98%EB%A0%A4%EB%8F%99%EB%AC%BC%20%EB%B0%9C%EB%B0%94%EB%8B%A5%20%EB%B3%B4%EC%8A%B5%20%EB%B0%A4 |
| 73편 | 3위 | 반려동물 극세사 담요 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%B0%98%EB%A0%A4%EB%8F%99%EB%AC%BC%20%EA%B7%B9%EC%84%B8%EC%82%AC%20%EB%8B%B4%EC%9A%94 |
| 72편 | 추천 | 칫솔 살균기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%B9%AB%EC%86%94%20%EC%82%B4%EA%B7%A0%EA%B8%B0 |
| 71편 | 1위 | 미니 무드등 가습기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%AF%B8%EB%8B%88%20%EB%AC%B4%EB%93%9C%EB%93%B1%20%EA%B0%80%EC%8A%B5%EA%B8%B0 |
| 71편 | 2위 | 가습기 청소 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B0%80%EC%8A%B5%EA%B8%B0%20%EC%B2%AD%EC%86%8C%20%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 71편 | 3위 | 디지털 온습도계 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%94%94%EC%A7%80%ED%84%B8%20%EC%98%A8%EC%8A%B5%EB%8F%84%EA%B3%84 |
| 70편 | 1위 | 싱크대 배수관 냄새 차단 트랩 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8B%B1%ED%81%AC%EB%8C%80+%EB%B0%B0%EC%88%98%EA%B4%80+%EB%83%84%EC%83%88+%EC%B0%A8%EB%8B%A8+%ED%8A%B8%EB%9E%A9 |
| 70편 | 2위 | 싱크대 문 걸이식 음식물 쓰레기통 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8B%B1%ED%81%AC%EB%8C%80+%EB%AC%B8%EA%B1%B8%EC%9D%B4+%EC%9D%8C%EC%8B%9D%EB%AC%BC+%EC%93%B0%EB%A0%88%EA%B8%B0%ED%86%B5 |
| 70편 | 3위 | 하부장 제습제/숯 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%95%98%EB%B6%80%EC%9E%A5+%EC%A0%9C%EC%8A%B5%EC%A0%9C+%EC%88%AF |
| 69편 | 추천 | 욕실 거울 김서림 방지 필름 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9A%95%EC%8B%A4%20%EA%B1%B0%EC%9A%B8%20%EA%B9%80%EC%84%9C%EB%A6%BC%20%EB%B0%A9%EC%A7%80%20%ED%95%84%EB%A6%84 |
| 68편 | 1위 | 흙 수분 측정기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%86%A0%EC%96%91%20%EC%88%98%EB%B6%84%20%EC%B8%A1%EC%A0%95%EA%B8%B0 |
| 68편 | 2위 | 식물 조명 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8B%9D%EB%AC%BC%20%EC%83%9D%EC%9E%A5%20LED%20%EC%A1%B0%EB%AA%85 |
| 68편 | 3위 | 분무기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8B%9D%EB%AC%BC%20%EB%B6%84%EB%AC%B4%EA%B8%B0 |
| 67편 | 1위 | 거울 물때 제거 클리너 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B1%B0%EC%9A%B8%20%EB%AC%BC%EB%96%84%20%EC%A0%9C%EA%B1%B0%EC%A0%9C |
| 67편 | 2위 | 세면대 전용 세정제 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%84%B8%EB%A9%B4%EB%8C%80%20%EC%84%B8%EC%A0%95%EC%A0%9C |
| 67편 | 3위 | 물기 스퀴지 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%AC%BC%EA%B8%B0%20%EC%8A%A4%ED%80%B4%EC%A7%80 |
| 66편 | 추천 | 구연산(세척용) | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B5%AC%EC%97%B0%EC%82%B0%20%EC%84%B8%EC%B2%99%EC%9A%A9 |
| 65편 | 1위 | 소파 밑까지 들어가는 로봇청소기 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%86%8C%ED%8C%8C%20%EB%B0%91%20%EB%A1%9C%EB%B4%87%EC%B2%AD%EC%86%8C%EA%B8%B0 |
| 65편 | 2위 | 먼지 청소봉 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EB%A8%BC%EC%A7%80%20%EC%B2%AD%EC%86%8C%EB%B4%89 |
| 65편 | 3위 | 틈새 브러시 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%ED%8B%88%EC%83%88%20%EC%B2%AD%EC%86%8C%20%EB%B8%8C%EB%9F%AC%EC%8B%9C |
| 64편 | 1위 | 계량스푼 세트 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B3%84%EB%9F%89%EC%8A%A4%ED%91%BC%20%EC%84%B8%ED%8A%B8 |
| 64편 | 2위 | 스테인리스 집게 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8A%A4%ED%85%8C%EC%9D%B8%EB%A6%AC%EC%8A%A4%20%EC%A7%91%EA%B2%8C |
| 64편 | 3위 | 실리콘 주걱 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%8B%A4%EB%A6%AC%EC%BD%98%20%EC%A3%BC%EA%B1%B1 |
| 63편 | 추천 | 욕실 배수구 거름망 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9A%95%EC%8B%A4%20%EB%B0%B0%EC%88%98%EA%B5%AC%20%EA%B1%B0%EB%A6%84%EB%A7%9D |
| 62편 | 1위 | 극세사 샤워가운 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EA%B7%B9%EC%84%B8%EC%82%AC%20%EC%83%A4%EC%9B%8C%EA%B0%80%EC%9A%B4 |
| 62편 | 2위 | 물기 안 남는 욕실화 | (미발급 · 임시 쿠팡 검색 링크) | https://www.coupang.com/np/search?q=%EC%9A%95%EC%8B%A4%ED%99%94 |
| 62편 | 3위 | 홈플래닛 욕실 걸이식 온풍기, NDQ2561 | 31,990원 | https://link.coupang.com/a/jvoCXjFbVI |
| 61편 | 1위 | K2 Safety 맥스 방한 귀마개 2개 귀도리 | 13,900원 | https://link.coupang.com/a/jvn0q6HwJw |
| 61편 | 2위 | 비바스탠다드 털안감 경량 방한 패딩 머플러 | 11,900원 | https://link.coupang.com/a/jvnYmqMx3c |
| 61편 | 3위 | MU랑 겨울 방한 넥워머 목토시 4P | 9,900원 | https://link.coupang.com/a/jvnWPW9Yho |
| 60편 | 추천 | 일본 슈즈 신발 트레이, 2개 | 9,800원 | https://link.coupang.com/a/jvozkA7Sgu |
| 59편 | 1위 | 타포 미니 스마트 Wi-Fi 플러그, 72mm, 1개 | 13,400원 | https://link.coupang.com/a/jvm9JdsG5Y |
| 59편 | 2위 | 엠비에프 24시간 절전형 타이머 콘센트 스위치 1구 MBF-TSW24A | 7,830원 | https://link.coupang.com/a/jvna5G393s |
| 59편 | 3위 | 써지오 개별 멀티탭 3구 DH-2039-RT + 안전커버 | 8,700원 | https://link.coupang.com/a/jvncmZGd2W |
| 58편 | 1위 | 메이킹필터 후드제조사 납품 국산 3중망 주방 후드필터, 1개 | 11,000원 | https://link.coupang.com/a/jvm4Ow1u9Y |
| 58편 | 2위 | 홈스타 맥스 렌지후드 클리너, 500ml, 1개 | 5,280원 | https://link.coupang.com/a/jvm79uAv6q |
| 58편 | 3위 | 플랜젯 후드싹망 잘라쓰는 대용량 주방후드커버 필터세트 | 11,500원 | https://link.coupang.com/a/jvm6Ev6CAe |
| 57편 | 추천 | 위너스 타임랙 환풍기용 10분, 1개 | 7,800원 | https://link.coupang.com/a/jvnftZR0ea |
| 56편 | 1위 | 마하 온도조절 미니 컵워머 화이트, M308 | 8,910원 | https://link.coupang.com/a/jvkOEQV40G |
| 56편 | 2위 | 대용량 316 스텐 보온 주전자 보온 티포트, 블랙, 1L | 11,900원 | https://link.coupang.com/a/jvkNryPylE |
| 56편 | 3위 | 코멧 진공 스테인리스 텀블러 + 손잡이 + 빨대뚜껑, 블랙, 900ml | 9,690원 | https://link.coupang.com/a/jvkL7UGjT2 |
| 55편 | 1위 | 무선 탁상용 선풍기 에어링 탁상팬 걸이형 서큘레이터, 화이트, DF-02 | 9,900원 | https://link.coupang.com/a/jvkKQD0D8u |
| 55편 | 2위 | 탐사 옷걸이형 퍼퓸방향 습기제거제 소프트코튼향, 200g, 4개 | 5,990원 | https://link.coupang.com/a/jvkIW3mre3 |
| 55편 | 3위 | 부케가르니 습기제거제 서랍형 본품, 45g, 20개 | 11,900원 | https://link.coupang.com/a/jvkGUDbHVs |
| 54편 | 추천 | 바세린 데일리 모이스처 핸드크림, 500ml, 2개 | 8,900원 | https://link.coupang.com/a/jvkEI2oXPF |
| 53편 | 1위 | 스피디 양면발열 손난로 겸 보조배터리 5200mAh, SPE-B2DHWP01, 블랙 | 8,990원 | https://link.coupang.com/a/jvgOWEiT8L |
| 53편 | 2위 | 하루온 붙이는 핫팩 50g 10개입, 2개 | 7,980원 | https://link.coupang.com/a/jvgNugLzm8 |
| 53편 | 3위 | 이지하임 4켤레 무압박 남녀공용 수면양말 세트 | 8,400원 | https://link.coupang.com/a/jvgGyuliea |
| 52편 | 1위 | 디오벨러 높은턱 360도 회전 트레이, 투명 | 7,990원 | https://link.coupang.com/a/jvgvLxI2i4 |
| 52편 | 2위 | 아케이바이 고급형 싱크대 도어 보관함, 화이트, 2개 | 10,890원 | https://link.coupang.com/a/jvgxYA8Saq |
| 52편 | 3위 | 길이조절 확장형 서랍 정리함, 화이트 | 8,300원 | https://link.coupang.com/a/jvgz2rrMjY |
| 51편 | 추천 | 보스코 720도 회전 주방수전헤드 3단 물분사형 수전 절수 싱크대 헤드, 1개 | 4,900원 | https://link.coupang.com/a/jvgpMR9ydE |
| 50편 | 1위 | 키레하 5세대 듀얼블레이드 양방향 만능 채칼 | 8,900원 | https://link.coupang.com/a/jvdREdYNMq |
| 50편 | 2위 | 리빙선데이 스마트 6종 채칼 세트 | 7,970원 | https://link.coupang.com/a/jvdTRc2hmS |
| 50편 | 3위 | 올릭 만능 슬라이서 채반 + 채칼 6종 세트 | 9,900원 | https://link.coupang.com/a/jvdVRhguw8 |
| 49편 | 1위 | 코멧 실리콘 물빠짐 식기건조 매트 특대형, 1개 | 7,190원 | https://link.coupang.com/a/jvcYilygI8 |
| 49편 | 2위 | 코멧 홈 모던 식기건조대 1단, 화이트+우드 | 12,270원 | https://link.coupang.com/a/jvcZVxM2y4 |
| 49편 | 3위 | 스토피아 식기건조 시그니처 물빠짐 트레이, 아이보리, 1개 | 6,900원 | https://link.coupang.com/a/jvc1v8BrYz |
| 48편 | 1위 | [10초 심층 세정] 초음파 과일 및 채소 세척기 | 11,820원 (정가 68,000 · 82%) | https://link.coupang.com/a/jvcsfglMRw |
| 47편 | 1위 | 홈백신 1분 스팀 전자레인지 클리너 10p, 1개 | 8,450원 | https://link.coupang.com/a/jtx7eX4hhI |
| 47편 | 2위 | nimin 초강력 기름때제거제 전자레인지 세정제 500ml, 2개 | 9,900원 | https://link.coupang.com/a/jtx73IYciy |
| 47편 | 3위 | 레이크젠 비산방지 전자레인지용 덮개, 밀키화이트 | 9,990원 | https://link.coupang.com/a/jtx59ln90m |
| 46편 | 1위 | Briturn 욕실 흡착식 절이식 수건걸이, 그레이, 1개 | 8,620원 | https://link.coupang.com/a/jtx42HBU7g |
| 46편 | 2위 | 코멧 홈 규조토 욕실 매트, 그레이 | 8,990원 | https://link.coupang.com/a/jtx29iSUSG |
| 46편 | 3위 | 네이처리빙 모던데일 뽀송 욕실 발매트 2p, 그레이 | 8,910원 | https://link.coupang.com/a/jtx4bl9Rvw |
| 45편 | 1위 | 로엔트 초음파 안경 세척기 가정용 주얼리 클리너, 퓨어클린 화이트, 1개 | 19,000원 | https://link.coupang.com/a/jtx13PBOtX |
| 44편 | 1위 | 반영구 펫 돌돌이 미세털 강력 제거 고양이 털 제거기, 1개, 화이트 | 10,930원 (정가 16,250 · 32%) | https://link.coupang.com/a/jtuBBzGNEW |
| 44편 | 2위 | 레니움 클린퍼 고양이털 제거기 대형, 2개, 심플그레이 | 15,900원 (정가 23,000 · 30%) | https://link.coupang.com/a/jtuHBRcJPg |
| 44편 | 3위 | 사계절 소파 커버 고탄력 소파덮개 샤닐 원단, 1개, 흰색 | 14,900원 (정가 31,800 · 53%) | https://link.coupang.com/a/jtuJoyJOG4 |
| 43편 | 1위 | THANKIN 304 스테인레스 스틸 항균 도마, 1개, 실버(XL 30x44) | 15,900원 (정가 37,200 · 57%) | https://link.coupang.com/a/js0tYruzFQ |
| 43편 | 2위 | 타오미 TPU 도마 스탠드 거치대 3구 SS01, 1개, 실버 | 15,900원 (정가 23,000 · 30%) | https://link.coupang.com/a/js0vGRO47M |
| 43편 | 3위 | 하세가와 도마 전용 브러시 수세미 CBB-100, 1개 | 14,200원 | https://link.coupang.com/a/js0xpxHF2O |
| 37편 | 1위 | 케이브로스 6구 전선 스트랩 전원 콘센트 멀티탭 정리함 세트, 화이트 | 14,700원 (정가 16,700 · 11%) | https://link.coupang.com/a/jpO6egtAOG |
| 37편 | 2위 | 바이솜 투명 케이블 선 정리 홀더 클립, CL95RA, 16개 | 9,900원 (정가 29,900 · 66%) | https://link.coupang.com/a/jpO4Jayhem |
| 37편 | 3위 | 메이크마인 PVC 바닥 케이블 전선 압방지 몰딩 3M 테이프형, 블랙 + 옐로우 | 15,550원 | https://link.coupang.com/a/jpO28MCmEm |
| 36편 | 추천 | 코멧 정수 필터 샤워기 + 리필 필터 12p 세트, 1개 | 11,780원 (정가 18,000 · 34%, 로켓배송, 상품평 5,800) | https://link.coupang.com/a/jpErehlz40 |
| 35편 | 추천 | 피어나다 틈새 실리콘 문풍지 35mm x 6m, 5개 | 12,500원 (1개당 2,500원, 무료배송, 상품평 76) | https://link.coupang.com/a/jm1edMj45A |
| 34편 | 1위 | 코멧 홈 단열 아일렛 암막 커튼 | 9,990원 (정가 20,900 · 52%, 사이즈 옵션 있음) | https://link.coupang.com/a/jmTli9ayBg |
| 34편 | 2위 | 쓰리엠 굿나잇 이어플러그 프리미엄, 1개, 15쌍 | 10,350원 | https://link.coupang.com/a/jmTpjqFDwq |
| 34편 | 3위 | 꿀잠구리 100% 암막 3D 입체 수면안대, 눈눌림 없는 빛샘방지 | 12,800원 (정가 20,000 · 36%) | https://link.coupang.com/a/jmTqPlKfTw |
| 33편 | 추천 | 닥터김강 전동 충전식 발각질제거기, 화이트 (USB 충전식) | 17,680원 (정가 69,900 · 74%, 상품평 6,842) | https://link.coupang.com/a/jmTgZbrilp |
| 32편 | 1위 | 홈스타 세탁조 클리너 버블워시, 200g, 2개 | 9,700원 (정가 11,800 · 17%) | https://link.coupang.com/a/jmQMHSV1Fc |
| 32편 | 2위 | 라인오브 드럼 세탁기 틈새 만능 청소솔 1+1, 2개, 블랙 | 4,900원 (정가 15,900 · 69%) | https://link.coupang.com/a/jmQOmFDKyy |
| 32편 | 3위 | 코멧 홈 세탁기 건조기 자석 도어 스토퍼, 화이트, 1개 | 5,790원 (정가 8,000 · 27%) | https://link.coupang.com/a/jmQP49oC5I |
| 30편 | 추천 | SMIRIA 보풀제거기 휴대용 의류 6중날 유무선 겸용, 화이트/블랙, M15 | 17,640원 (정가 36,900 · 52%, 상품평 164) | https://link.coupang.com/a/jmkOzjA4gm |
| 29편 | 1위 | 핑기 차량용제습제 미니싱글팩 150g, 반복 재사용가능, 1개 | 10,800원 | https://link.coupang.com/a/jlbXgPv5no |
| 29편 | 2위 | 소낙스 김서림 방지제 관리용품, 500ml, 1개 | 10,210원 (정가 19,300 · 47%) | https://link.coupang.com/a/jlbYm9WGg8 |
| 29편 | 3위 | 불스원 레인OK 성에제거 스프레이, 1개, 400ml | 7,470원 (정가 12,400 · 39%) | https://link.coupang.com/a/jlbZlHwz3k |
| 28편 | 1위 | 홈스타 바르는 곰팡이 싹 세정제, 120ml, 3개 | 10,490원 (정가 10,700 · 1%) | https://link.coupang.com/a/jkQdX8cngi |
| 28편 | 2위 | Vtech 곰팡이와 세균방지용 타일줄눈 보수제 200g, 2개 | 10,270원 | https://link.coupang.com/a/jkQeW3ZLoW |
| 28편 | 3위 | 스카치브라이트 타일 및 틈새 브러쉬, 혼합색상, 2개 | 7,050원 | https://link.coupang.com/a/jkQbWQOUBE |
| 27편 | 추천 | 루베나 KC인증 무선 전동 미니 다지기 6중날 강화유리, 1개, 그린 | 29,400원 (정가 60,000 · 51%) | https://link.coupang.com/a/jkFP1DBwVV |
| 26편 | 1위 | 코멧 홈 메쉬 침구 세탁망 XL 120 x 120 cm, 화이트, 1개 | 6,990원 (정가 9,990 · 30%) | https://link.coupang.com/a/jjwPrPS3dA |
| 26편 | 2위 | 투데이리빙 2개 세트 원형 이불 건조대 옷걸이 빨랫대, 실버 | 7,900원 (정가 38,000 · 79%) | https://link.coupang.com/a/jjwQV19bqu |
| 26편 | 3위 | 체루미 대형 양면 먼지 제거 브러쉬 1+1, 2개, 화이트레드 | 4,900원 (정가 10,000 · 51%) | https://link.coupang.com/a/jjwSVrDtAG |
| 25편 | 1위 | 코멧 싱크대 배수구 거름망, 500개 | 4,490원 (정가 15,700 · 71%) | https://link.coupang.com/a/jjbFJdAgSa |
| 25편 | 2위 | 코멧 클린마스터 삼중 압축기 뚫어뻥, 블랙 | 4,490원 (정가 8,900 · 49%) | https://link.coupang.com/a/jjbEGtssLI |
| 25편 | 3위 | 올데잇 국내 특허 냄새제거 자동개폐 싱크대 전용 배수구 트랩 대형, 실버, 1개 | 7,500원 (정가 7,500) | https://link.coupang.com/a/jjbDNlJJ1M |
| 24편 | 추천 | 린보 12L 미니 세탁기 소형 속옷 양말 전용 탈수 일체형 세탁기 저소음 강력세척, 화이트, F7906 | 36,600원 (정가 73,600 · 50%, 상품평 417) | https://link.coupang.com/a/jibk72Ywfc |
| 23편 | 1위 | 코멧 결로방지 물흡수 테이프 10cm x 5m, 1개 | 10,640원 (정가 17,300 · 38%) | https://link.coupang.com/a/jhSlGVHi2K |
| 23편 | 2위 | 두리테크 단열 에어캡 창문형 뽁뽁이 3중 냉기차단, 1개 | 16,900원 (정가 27,800 · 39%) | https://link.coupang.com/a/jhSnOntU9k |
| 23편 | 3위 | 홈플래닛 대용량 옷걸이형 제습제, 400g, 10개 | 11,990원 (정가 18,900 · 36%) | https://link.coupang.com/a/jhSjQAQtbM |
| 22편 | 1위 | 코멧 키친 접이식 레인지 가림막 아이보리 + 파우치 세트, 1세트 | 15,890원 (정가 29,000 · 45%) | https://link.coupang.com/a/jhwznTqxOe |
| 22편 | 2위 | 생활상점 오일쉴드 주방 보호필름 투명 시트지 오염방지 기름방지, 1개 | 14,900원 (정가 28,900 · 48%) | https://link.coupang.com/a/jhwATWH6vQ |
| 22편 | 3위 | 탐사 기름때 세정제, 780ml, 4개 | 12,640원 (정가 17,580 · 28%) | https://link.coupang.com/a/jhwCqeQxSm |
| 21편 | 추천 | 리바인 무선 만능 전동 다용도 화장실 욕실 청소기 9in1 분리형 방수, 1개, 화이트 | 36,480원 (정가 39,800 · 8%, 상품평 458) | https://link.coupang.com/a/jhlG1cm0RM |
| 20편 | 1위 | 엔루즈 흡착식 물빠짐 음식물 쓰레기 거름망, 1개, 화이트 | 6,620원 (정가 25,800 · 74%) | https://link.coupang.com/a/jgc4JrqSPY |
| 20편 | 2위 | 코멧 생분해 음식물쓰레기 봉투 50매, 1개, 3.5L | 9,990원 (정가 13,900 · 28%) | https://link.coupang.com/a/jgc5GjMnzE |
| 20편 | 3위 | 코멧 키친 주방 걸이형 휴지통 7L, 화이트 | 7,980원 (정가 13,500 · 40%, 상품평 1,475) | https://link.coupang.com/a/jgc2ijl8jQ |
| 19편 | 1위 | 왓템 혁신 무타공 문걸이 핸거 후크 12구, 1개, 아이보리-내추럴 | 18,300원 (정가 25,800 · 29%) | https://link.coupang.com/a/jfRTbTFMia |
| 19편 | 2위 | 코멧 이동식 틈새 선반, 화이트, 1개 | 12,990원 (정가 19,800 · 34%) | https://link.coupang.com/a/jfRRnGRbtA |
| 19편 | 3위 | Veralool 튼튼한 세탁기 건조기 선반 3단, 1개, 화이트 | 14,070원 (정가 19,750 · 28%, 72×25×155cm·내경 68cm·리뷰 119개) | https://link.coupang.com/a/jfRPDF0YtU |
| 18편 | 추천 | 홈플래닛 핸디형 스탠드 스팀다리미, MW-801 | 26,990원 (정가 59,900 · 54%, 예열 15초·물통 280ml·1,500W·0.87kg) | https://link.coupang.com/a/jfHdQlHYcu |
| 17편 | 1위 | leoq 높이조절 슈즈렉 현관 신발장 정리대, 10개, 오프화이트 | 16,900원 (정가 40,000 · 57%) | https://link.coupang.com/a/jecS7tJizA |
| 17편 | 2위 | 카프 가정 휴대용 신발 건조기 KF-DL3, 화이트 | 14,900원 (정가 21,900 · 31%) | https://link.coupang.com/a/jecUsBSaf6 |
| 17편 | 3위 | 코멧 홈 미끄럼방지 쿠션 코일 현관 매트, 그레이 + 블랙, 1개 | 10,990원 (정가 18,000 · 38%) | https://link.coupang.com/a/jecVWy3vLU |
| 16편 | 추천 | 프리라벨 무선 차량용 진공 청소기 에어건, 블랙, LS-3000 | 24,210원 (정가 34,800 · 30%) | https://link.coupang.com/a/jd2iDrlJbE |
| 15편 | 1위 | 스피디 양면발열 손난로 겸 보조배터리 5200mAh, SPE-B2DHWP01, 블랙 | 8,400원 (정가 29,660 · 71%) | https://link.coupang.com/a/jcTwbK5GeW |
| 15편 | 2위 | 모노픽 겨울 방한 목토시 프리미엄 넥워머, 2장 세트 | 9,800원 (정가 24,500 · 60%) | https://link.coupang.com/a/jcTx1R7zi0 |
| 15편 | 3위 | 오브엔 발 편한 겨울 방한 양털 털깔창, 1세트 | 8,400원 (정가 12,870 · 34%) | https://link.coupang.com/a/jcTzklAHq8 |
| 14편 | 1위 | 오지렌 네임스티커 감열식 라벨프린터 라벨기 화이트, WP9529(화이트), 1개 | 19,900원 (정가 21,890 · 9%) | https://link.coupang.com/a/jcnhSq4Ubk |
| 13편 | 1위 | 코멧 냉장고 정리 트레이, 투명, 10개 | 6,310원 (정가 7,900 · 20%) | https://link.coupang.com/a/jbe22QZUE8 |
| 13편 | 2위 | 코멧 국내생산 BPA FREE 클리어 직사각 밀폐용기, 4개, 400ml | 8,590원 (정가 14,270 · 39%) | https://link.coupang.com/a/jbe5Rr8Ism |
| 13편 | 3위 | 탐사 대용량 냄새 잡는 냉장고 탈취제 녹차성분 함유, 420g, 2개 | 5,100원 (정가 10,400 · 50%) | https://link.coupang.com/a/jbe8bOr8zQ |
| 12편 | 1위 | Vacbird 이불정리 압축팩 진공 펌프 세트 3D 입체 특대형 겨울이불 패딩 수납 압축 재사용, 1세트, 9개입 | 6,690원 (정가 29,990 · 77%) | https://link.coupang.com/a/jaIyZ7rUA0 |
| 11편 | 1위 | 살림리안 착붙 튼튼 무타공 욕실 일자 수납선반, 2개, 프리미엄 블랙 | 9,650원 (정가 22,100 · 56%) | https://link.coupang.com/a/i9zBszqOfA |
| 11편 | 2위 | 코멧 물기제거기, 1개 | 5,010원 (정가 7,700 · 34%) | https://link.coupang.com/a/i9zDojLyns |
| 11편 | 3위 | 리빙베이 하수구 배수구 거름망 화장실, 20개 | 3,900원 (정가 12,900 · 69%) | https://link.coupang.com/a/i9zEZO8Nrg |
| 10편 | 1위 | 발본다 휴대용 미니 실링기 봉지 과자 비닐 밀봉기 충전식 가정용, White, 1개 | 8,900원 (정가 10,900 · 18%) | https://link.coupang.com/a/i836sxkqqa |
| 9편 | 1위 | VoltMate 무선 고압세척기 고압세차기 휴대용 세차기 6in1 다기능 4000mAh 듀얼 배터리 5m 호스 접이식 물통 등 세트 포함, 블랙, 8107 | 53,850원 (정가 198,500 · 평점 4.5/645) | https://link.coupang.com/a/i7UQXgEXRc |
| 8편 | 1위 | 코멧 홈 메쉬 사각 세탁망 50 x 60 cm, 화이트, 4개 | 5,030원 (정가 10,900) | https://link.coupang.com/a/i7oAKsWZZ6 |
| 8편 | 2위 | 코멧 홈 건조기 양모 울드라이어볼 6p 세트 파우치 포함, 화이트/그레이, 1세트 | 7,450원 (정가 13,000) | https://link.coupang.com/a/i7ozUUYQw0 |
| 8편 | 3위 | 세탁기 먼지 제거 거름망 통돌이 세탁기 빨래망, 5개, 푸른 색 | 3,800원 (정가 13,800) | https://link.coupang.com/a/i7oBEJqGCi |
| 7편 | 1위 | SHILONG 무선 송풍기 21V 대포 충전식 대형 송풍기 낙엽 청소 배터리 2개, 1세트 | 65,900원 (정가 129,800) | https://link.coupang.com/a/i6pdlc6eOq |
| 6편 | 1위 | 코멧 스프레이 밀대걸레 + 극세사 패드 5개 + 다용도 클리너 1개 | 9,820원 (정가 32,000) | https://link.coupang.com/a/i6fMZwWUCa |
| 6편 | 2위 | 홈스타 핑크파워 욕실 찌든때 클리너, 750ml, 1개 | 6,250원 (정가 10,900) | https://link.coupang.com/a/i6fOHdpRrE |
| 6편 | 3위 | 모디케이 일회용 창틀틈새 청소브러시 본품5+리필10개, 5개, 민트 | 5,290원 (정가 6,400) | https://link.coupang.com/a/i6fPVqZiFw |
| 5편 | 1위 | 코멧 홈 벨벳 논슬립 옷걸이, 그레이, 30개 | 9,350원 (정가 16,920) | https://link.coupang.com/a/i5JAG4J7ts |
| 5편 | 2위 | 코멧 홈 프리미엄 속옷 정리함 4종(6칸+7칸+12칸+24칸) | 9,010원 (정가 12,990) | https://link.coupang.com/a/i5JBucvooS |
| 5편 | 3위 | 코멧 홈 메쉬 옷정리함 L size 2p + M size 2p | 7,700원 (정가 16,500) | https://link.coupang.com/a/i5JChN3aJU |
| 4편 | 1위 | 코멧 홈 길이조절 접시 정리대, 화이트 | 5,790원 | https://link.coupang.com/a/i4AOQSdWW4 |
| 4편 | 2위 | 코멧 확장형 씽크인 주방 선반, 화이트 | 7,650원 (정가 15,000) | https://link.coupang.com/a/i4AP5Ac8fQ |
| 4편 | 3위 | 디심플 주방 씽크대 하부장 슬라이딩 후라이팬 정리대 | 4,990원 (정가 20,000) | https://link.coupang.com/a/i4AQZ4U8qa |
| 3편 | 1위 | 베이스알파에센셜 프리미엄 방한 거실화 (2개) | 9,480원 (정가 13,200) | https://link.coupang.com/a/i34I1A2LgO |
| 3편 | 2위 | 코멧 국내생산 사계절 우레탄 문풍지 3M, 5개 | 6,010원 (정가 6,600) | https://link.coupang.com/a/i34KVLACPc |
| 3편 | 3위 | 홈플래닛 무드 라이팅 USB 미니 가습기 600ml | 8,490원 (정가 15,000) | https://link.coupang.com/a/i34MDgG2dU |
| 2편 | 1위 | 더자리 마이블랭킷 극세사 담요 | 10,900원 (정가 14,900) | https://link.coupang.com/a/i2yc2SUmtM |
| 2편 | 2위 | 아필코 욕실 화장실 규조토발매트 | 6,810원 (정가 13,300) | https://link.coupang.com/a/i2yeTZXd1w |
| 2편 | 3위 | 샤바스 데일리 버블 광 수세미 8개입 | 7,720원 (정가 9,200) | https://link.coupang.com/a/i2yguu42to |
| 1편 | 1위 | 히즈엔 무선 동작 감지 센서등 LED 조명 | 8,700원 | https://link.coupang.com/a/i0LwueMmzY |
| 1편 | 2위 | 쥬롬 마그네틱 선정리 홀더 6개 | 6,300원 | https://link.coupang.com/a/i0LmKnakeq |
| 1편 | 3위 | 필립스 보풀제거기 GC-026 | 12,900원 (정가 25,000) | https://link.coupang.com/a/i0Lai3Dxtc |

## 다음에 상품을 추가할 때
- **사이트에는 가격을 표시하지 않습니다(2026-12-01 해선님 지시).** 상품 가격·정가·할인율·회차 합계 금액을 카드나 섹션 부제·제목에 쓰지 않고, 방문자가 `쿠팡에서 보기` 버튼을 눌러 쿠팡 페이지에서 직접 가격을 확인하게 합니다. 위 표의 가격은 내부 기록용이며 사이트로 옮기지 않습니다.
- `index.html`의 해당 `<section>` 안 `.cards`에 `<article class="card" data-title="상품명 검색어">`를 복사해 추가하면 검색·필터가 자동으로 잡힙니다. (2026-12-26 현재 전체 카드 179개)
- 카드마다 편수 배지(`tag ep4`/`tag ep3`…), 순위(`tag rank`), 상품명, 한 줄 이유, `a.buy` 링크(target="_blank" rel="noopener")를 채웁니다. **가격 표시 요소(`p-price`)는 두지 않습니다.** 새 회차를 넣을 때는 `.chips`의 `전체 N` 숫자와 `N편 · 최신` 칩도 함께 바꿉니다.
- 섹션 부제는 `2026.12.01 · 3종`처럼 날짜와 수량만 적고 금액·할인 정보는 넣지 않습니다.
- 하단 파트너스 대가성 문구는 지우지 마세요(쿠팡파트너스 필수).

## 카톡 오픈채팅 안내 (유지)
- 사이트 상단 헤더의 노란 배너(`a.kakao`)와 하단 링크의 **카톡 오픈채팅** 버튼은 해선님이 요청한 안내라서 빼지 마세요.
- 문구: `💬 매번 사이트 들어오기 귀찮다면? 카톡 오픈채팅에서 핫딜 뜨면 바로 알려드려요` · 링크: **https://open.kakao.com/o/phj7NbZi** (새 탭 열기, `target="_blank" rel="noopener"`)
- 유튜브 설명·고정 댓글과 인스타 캡션의 오픈채팅 안내 문구도 같은 링크를 씁니다.

## 인스타 프로필 링크
- 인스타 웹에서는 웹사이트 칸이 비활성("링크 수정은 모바일에서만 가능합니다"). **인스타 앱 → 프로필 편집 → 웹사이트**에 위 주소를 넣어야 합니다.
