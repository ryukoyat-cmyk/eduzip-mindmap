# 에듀집 교육용 웹앱 마인드맵

제공된 에듀집 로데이터에서 기능 설명이 있는 사례를 교과별·주제별로 분류한 인터랙티브 마인드맵입니다.

## 접속 주소
- **사용자 지정 경로**: https://재윤.kr/eduzip (Cloudflare Worker 경로 라우팅 설정됨)
- **GitHub Pages**: https://ryukoyat-cmyk.github.io/eduzip-mindmap/ (**저장소 설정에서 Pages 활성화 필요**)
- **저장소**: https://github.com/ryukoyat-cmyk/eduzip-mindmap

## GitHub Pages 최초 활성화 (저장소 소유자 1회 설정)
1. 저장소 **Settings → Pages**를 엽니다.
2. **Build and deployment → Source**에서 **GitHub Actions**를 선택합니다.
3. **Actions** 탭에서 `Deploy Eduzip mindmap to GitHub Pages` 워크플로를 다시 실행합니다.
4. 워크플로가 성공하면 GitHub Pages 주소가 활성화되고, 커밋 시 자동으로 업데이트됩니다.

현재 GitHub 앱 권한으로는 Pages 최초 활성화를 할 수 없습니다. 따라서 최초 활성화 이전에는 워크플로가 실패하며, 위 절차가 필요합니다.

## 구현
- 단일 정적 HTML 파일 (`index.html`), Noto Sans KR 인라인 폰트
- 데스크톱·가로 화면 좌→우 전개 / 세로 화면 상→하 전개
- 노드 클릭·접기·펼치기, 드래그 이동, 확대·축소 및 검색
- 중복 교과 앱은 각각 표시하고 설명이 없는 항목 제외
- 하단 원문 링크 및 핵심 설명

## /eduzip 경로 구조
DNS에는 경로(`/eduzip`)를 지정할 수 없습니다. 기존 `재윤.kr`의 Cloudflare Worker를 유지하면서 해당 경로에 **별도 Cloudflare Worker Route**를 구성했습니다. Pages 활성화 이전에는 해당 Worker가 저장소의 `main/index.html` 원본을 임시로 가져올 수 있도록 구성되어 있습니다. GitHub Pages가 활성화되면 Pages 배포본이 우선됩니다.

## 유의사항
원본 CSV를 재구성한 교육용 탐색 서비스입니다. 외부 서비스의 현재 운영 여부는 보장되지 않습니다.
