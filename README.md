# 산곡역 자이힐스테이트 하늘채 — modelhouse.eruda.kr 랜딩

- 라이브 주소: **https://modelhouse.eruda.kr/**
- 병행 주소: **https://vip.eruda.kr/** (같은 내용, `sangokxi-official/sangokxi-official.github.io`)
- 정본(源): `vip.eruda.kr` 배포본을 2026-12-10에 그대로 복제하고 `CNAME`·`canonical`·`og:url`·`og:image`·JSON-LD·`sitemap.xml`·`robots.txt`만 `modelhouse.eruda.kr`로 바꾼 것.
- 방문예약 폼(구글폼 `1FAIpQLSdqUy4WBMFuWrciAhOCYx-BhXFupqbf_LggzlmqCD-ial2TWQ`)·`?c=` 유입 추적·`ad-guard.js` 도배 방어는 `vip.eruda.kr`과 동일하게 유지.

## 구성

```
index.html                 메인 (1페이지 랜딩)
privacy/index.html         개인정보처리방침
assets/site.css            전체 스타일
assets/site.js             노선도 메뉴·평면 탭·라이트박스·구글폼 전송·유입경로 추적
assets/ad-guard.js         광고 유입 감지·폼 도배 방어
assets/img/, assets/font/  이미지 23장 · Pretendard 4종
CNAME                      modelhouse.eruda.kr
robots.txt, sitemap.xml    새 주소 기준
```

## 운영 메모

- `vip.eruda.kr` 사이트 내용을 고칠 때는 이 저장소에도 같은 수정을 반영해야 두 주소가 같게 유지된다.
- DNS: 가비아 `eruda.kr` → `CNAME modelhouse → sangokxi-hills.github.io.` (TTL 600).
