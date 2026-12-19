# STRUCTURE · choidespa-sample (v0.1 · 원페이지 · 브라운 살롱)

```
choidespa-sample/
├─ index.html            단일 파일(CSS · JS 인라인) · 모노그램 SVG symbol(#cd-mono) 포함
├─ cd-pretendard.woff2   한글 본문(쓴 글자만 · 글자 추가 시 다시 만들기)
├─ cd-marcellus.woff2    영문 제목(라틴만)
├─ og-cd.jpg · favicon-cd.png
├─ wrangler.toml         name = choidespa-sample
├─ .assetsignore         img/ · _old/ · 문서 배포 제외
├─ img/                  사장님 사진 33장 + _원문.md (배포 제외)
├─ _old/_src_index.html  모노그램 넣기 전 원본 틀({MW}{MH}{MD})
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림)
```

## 섹션 순서
헤더(+ `.snav` 휴대폰) → `.hero.dark#top` → `.flow` → `#about` → `.flow` → `#finder` → `#menu.dark`(#g1–g5) → `#visit` → `#reserve`(예약 카드) → 푸터 → `.quick`(휴대폰).

## 규칙
- 색: --brown #2E1E17 · --cream #F5EFE7 · --ivory #EDE3D6 · --card #FBF8F3 · --soft #6B5A4F · --gold #B39A74 · --gold-t #CDB48C.
- 어두운 영역(.dark · .quick · 푸터)은 --focus 아이보리, 예약 카드는 브라운.
- 흐름 찾기: `.chip[data-go]` → go('#gN') → `.grp.hl` 2.4초 · 탭 `.on`.
- 흐르는 선: `.flow path[pathLength=1]` · setInterval 30ms.

## 링크
- 네이버 예약 naver.me/Fto9PFhw · 카카오채널 pf.kakao.com/_xjJuyn · 전화 tel:050713993632 · 플레이스 2076330122 · 인스타 choi.de.spa_official · 블로그 choi_de_spa
