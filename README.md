# 튼튼과외 정적 홈페이지

상담 유도 목적의 GitHub Pages용 정적 홈페이지 패키지입니다.

## 포함 범위

- 홈: `index.html`
- 기본 안내 페이지: `pages/`
- 지역별 안내 페이지: `regions/`
- 공통 CSS: `assets/css/style.css`
- 공통 JS: `assets/js/main.js`
- 검색엔진용 파일: `robots.txt`, `sitemap.xml`

## 페이지 구성

- 총 HTML 페이지: 83개
- 지역 페이지: 70개
  - 서울특별시 25개 구
  - 부산광역시 15개 구
  - 대구광역시 7개 구
  - 인천광역시 9개 구
  - 광주광역시 5개 구
  - 대전광역시 5개 구
  - 울산광역시 4개 구

이번 지역 페이지는 사용자가 요청한 “구 단위” 기준으로 구성했으며, 군 지역은 포함하지 않았습니다.

## 외부 상담 링크

외부 이동 링크는 `<a href>`가 아니라 버튼의 `onclick` 방식으로 처리했습니다.

파일 위치: `assets/js/main.js`

현재 값:

```js
var targetUrl = 'https://www.naver.com';
```

최종 상담 링크가 바뀌면 위 URL만 수정하면 됩니다.


## 모바일 최적화 반영 사항

- 900px 이하 화면에서 모바일 메뉴 토글 버튼이 표시됩니다.
- 560px 이하 화면에서 상단 CTA는 숨기고 하단 고정 CTA를 중심으로 상담 이동을 유도합니다.
- 버튼과 내부 링크의 터치 영역을 최소 44px 이상으로 조정했습니다.
- 모바일에서 제목 크기, 카드 여백, FAQ, 지역 링크 목록, 표 스크롤을 조정했습니다.
- iPhone 하단 안전 영역을 고려해 하단 고정 CTA에 `env(safe-area-inset-bottom)`을 적용했습니다.

## GitHub Pages 업로드 방법

1. GitHub에서 새 저장소를 만듭니다.
2. ZIP 압축을 푼 뒤, 폴더 안의 파일 전체를 저장소 루트에 업로드합니다.
3. 저장소의 `Settings > Pages`로 이동합니다.
4. `Deploy from a branch`를 선택합니다.
5. Branch를 `main`, 폴더를 `/root`로 선택 후 저장합니다.
6. 배포 주소가 발급되면 `sitemap.xml`, `robots.txt`, 각 HTML의 canonical URL을 실제 주소에 맞게 바꾸는 것이 좋습니다.

## canonical / sitemap 주소 수정

현재 기본 주소는 아래 placeholder로 되어 있습니다.

```txt
https://your-github-username.github.io/tuntun-tutoring
```

실제 GitHub Pages 주소 예시는 다음과 같습니다.

```txt
https://사용자명.github.io/저장소명
```

배포 주소가 확정되면 전체 파일에서 `https://your-github-username.github.io/tuntun-tutoring`를 실제 주소로 일괄 치환하세요.

## 네이버 서치어드바이저 등록 순서

1. 네이버 서치어드바이저에 접속합니다.
2. 사이트를 등록합니다.
3. HTML 파일 업로드 또는 메타태그 방식으로 소유 확인을 진행합니다.
4. `robots.txt`가 접근 가능한지 확인합니다.
5. `sitemap.xml` 주소를 제출합니다.
6. 주요 페이지 URL을 수집 요청합니다.

## 제작 기준

- 확인되지 않은 “국내 1위”, “최저가”, “공식 인증”, 미확인 후기, 과장 수치 표현은 제외했습니다.
- 이미지가 없는 조건으로 제작되어 외부 이미지 의존성이 없습니다.
- 내부 링크는 검색엔진 수집을 위해 일반 `<a href>` 방식으로 유지했습니다.
- 모바일 반응형 CSS, 모바일 메뉴 토글, 터치 친화형 버튼, 하단 고정 CTA 버튼을 포함했습니다.
