# 픽셀스튜디오 회사 사이트

픽셀스튜디오의 회사 홈페이지입니다. 빌드 과정이 없는 정적 사이트라, 파일을 고쳐서 올리면 그대로 반영됩니다.
Link·Lune 앱의 서버·저장소와는 따로 관리합니다(회사 사이트를 고친다고 서비스를 다시 배포하지 않습니다).

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 사이트 전체(회사 소개 → 서비스(앱마다 안전 안내 포함) → 고객지원 → 회사 정보) |
| `assets/styles.css` | 스타일. 색은 맨 위 `:root`의 변수와 `.c-*` 클래스에 모여 있습니다 |
| `assets/pixel-field.svg` | 첫 화면의 픽셀 그림 |
| `assets/shot-*.jpg` | 서비스(Link) 칸의 앱 화면 |
| `assets/lune-shot-*.jpg`, `assets/lune-icon.png` | 서비스(Lune) 칸의 앱 화면과 앱 아이콘. 앱 화면은 Lune 저장소의 화면 테스트 이미지(`app/test/goldens`)를 480×975로 줄인 것 |
| `assets/snapmark-shot-*.jpg` | 서비스(snapmark) 칸의 앱 화면. url-bookmark 저장소의 스토어 스크린샷(`design/store/phone-1·2·3`, 1080×1920)에서 폰 화면 부분(가로 194~892, 세로 465~1920)만 잘라 480×1001로 줄인 것. 아이콘은 그림 파일 없이 `index.html`에 SVG로 넣었습니다 |
| `snapmark/privacy.html` | snapmark 앱의 개인정보 처리방침. 서버가 없는 앱이라 이 사이트에 둡니다. Play Console의 개인정보처리방침 URL로 이 주소(`https://pixelstudiohq.com/snapmark/privacy.html`)를 씁니다 |
| `snapmark/privacy-20261106.html` | snapmark 개인정보 처리방침의 이전 판(2026-11-06 시행, 광고를 넣기 전). 검색에 안 잡히게 `noindex`를 달았고, 지금 방침의 머리말과 13번에서 링크합니다 |
| `snapmark/terms.html` | snapmark 앱의 서비스 이용약관. Play Console의 판매자 상태 화면에 서비스 약관 URL(`https://pixelstudiohq.com/snapmark/terms.html`)로 씁니다 |
| `healthfit/privacy.html` | 헬스핏(갤럭시 워치 근력운동·컨디션 앱)의 개인정보 처리방침. 서버가 없는 앱이라 이 사이트에 둡니다. Play Console의 개인정보처리방침 URL과 앱 설정 화면이 이 주소(`https://pixelstudiohq.com/healthfit/privacy.html`)를 씁니다. 6번의 '삼성 헬스 센서 고지'는 앱의 `LegalNotices.SAMSUNG_SENSOR_NOTICE`와 같은 글이어야 합니다 |
| `doni/privacy.html` | 도니(월급날까지 하루에 쓸 돈을 알려 주는 가계부 앱, 옛 이름 가계북)의 개인정보 처리방침. 서버가 없는 앱이라 이 사이트에 둡니다. Play Console의 개인정보처리방침 URL과 AdMob 동의 메시지가 이 주소(`https://pixelstudiohq.com/doni/privacy.html`)를 씁니다. 원문은 pay-book 저장소 `docs/privacy-policy.md`이고, 앱 동작(광고, 백업, 권한)이 바뀌면 원문을 먼저 고친 뒤 이 페이지와 시행일을 바꿉니다 |
| `assets/legal.css` | 약관·정책 문서 페이지의 스타일 |
| `404.html` | 없는 주소로 들어왔을 때 |

## 고칠 때 지킬 것

- **회사 컨셉은 '모바일 앱 스튜디오', 슬로건은 "세상을 조금 더 편하게, 이롭게"입니다.** 매칭 플랫폼·연결 서비스
  회사로 소개하지 않습니다. 앱은 지금 Link·Lune·snapmark를 보여 주며, 새 앱(AI 채팅·가계북 등)은 나중에 추가합니다.
- **snapmark는 Google Play 정식(프로덕션) 출시 전이라 '출시 준비 중'을 붙여 두었습니다.** 출시하면 서비스 칸 이름 옆
  (`북마크 앱 · 출시 준비 중`)과 회사 소개의 운영 중인 앱(`snapmark(출시 준비 중)`)에서 지웁니다.
- **회사의 사이트입니다.** Link 앱의 보라색·말풍선 로고, Lune 앱의 아이콘·달빛 그라데이션(보라 → 분홍 → 살구),
  snapmark 앱의 노란색(#FFE24A)·책갈피 아이콘은 '서비스' 칸과 첫 화면의 서비스 배지 안에서만 씁니다.
- **외주 포트폴리오처럼 읽히는 구성을 넣지 않습니다** — 하는 일(기획·디자인·개발), 작업 과정, 쓰는 기술, 제휴 문의 같은 것.
- **회사 정보에는 상호·대표자·사업자등록번호·통신판매업 신고번호·이메일만 적습니다.** 주소와 전화번호는 넣지 않습니다
  (전체 사업자 정보는 Link·Lune 각 서비스의 약관 및 정책 페이지에 있습니다).
- 확인할 수 없는 숫자(이용자 수 등)는 적지 않습니다.
- 스크립트를 쓰지 않습니다. `index.html`의 보안 정책(CSP)이 같은 저장소의 스타일·그림만 허용합니다 —
  바깥 글꼴·스크립트·그림을 넣으면 표시되지 않습니다. 태그에 `style="…"`을 직접 쓰는 것도 막혀 있으니 클래스를 씁니다.
- 약관·정책 링크는 각 서비스 서버를 가리킵니다. Link는 `https://api.link.pixelstudiohq.com/api/policies/…`,
  Lune은 `https://api.lune.pixelstudiohq.com/legal/…`입니다.
- 서버가 없는 앱(snapmark, 헬스핏, 도니)의 정책은 이 사이트의 `<앱>/` 폴더에 둡니다. 앱 동작(권한, 광고, 백업)이 바뀌면
  방침도 함께 고치고 시행일을 바꿉니다. 바꾸기 전 판은 `snapmark/privacy-<시행일>.html`로 남기고 13번에 이력을 적습니다.
  snapmark의 AdMob 광고와 광고 없애기 구독은 2026-11-28에 넣었습니다(1~4·6~10번). 광고 형식, 광고 SDK, 결제 방식이 바뀌면 그 항목들을 함께 고칩니다.

## 미리 보기

```
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000` 을 엽니다.

## 반영

`main` 브랜치에 올리면 GitHub Pages가 1~2분 안에 반영합니다.

```
git add -A && git commit -m "문구 수정" && git push
```
