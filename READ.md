# 2조 테마별 여행 코스 추천 (`oss-03-travelcourse`)

## 1. 프로젝트 소개
취향과 상황에 따라 선택할 수 있는 테마별 여행 코스(당일치기 힐링, 로컬 맛집 탐방, 감성 야경 투어)와 시간대별 추천 일정·비용·추천 포인트를 소개하는 웹 사이트입니다.

## 2. 팀원 및 역할
- **홍지윤**: 코스 1 (당일치기 힐링) 페이지 제작, 저장소 관리 및 GitHub Pages 배포 설정
- **김민준**: 코스 2 (로컬 맛집 탐방) 페이지 제작 및 협업 문서/발표 자료 분담
- **김지원**: 코스 3 (감성 야경 투어) 페이지 제작, 공통 스타일(`style.css`)·레이아웃·반응형 품질 관리

## 3. 폴더 및 페이지 구조
- `index.html`: 메인 홈 및 테마별 추천 코스 요약표
- `style.css`: 공통 테마(딥 네이비 & 앰버 골드), Flexbox 카드 레이아웃, 반응형 스타일
- `pages/course1.html`: 코스 1 (당일치기 힐링) 상세 페이지
- `pages/course2.html`: 코스 2 (로컬 맛집 탐방) 상세 페이지
- `pages/course3.html`: 코스 3 (감성 야경 투어) 상세 페이지
- `images/`: 페이지별 대표 이미지 저장 폴더
- `docs/`: 발표 자료 및 프로젝트 문서 폴더

## 4. 배포 링크 (GitHub Pages)
- 배포 URL: `https://hongjiyoon2026068159.github.io/oss-03-travelcourse/`
- PC 및 모바일·태블릿 브라우저에서 접속하여 레이아웃과 내비게이션 동작을 확인할 수 있습니다.

## 5. 사용 기술 및 도구
- **HTML5**: 시맨틱 태그(`header`, `nav`, `main`, `section`, `figure`, `table`, `footer`), 접근성(`alt`, `caption`)
- **CSS3**: CSS 변수(`:root`), Flexbox(`.card-list`, `.card`), 반응형 미디어 쿼리
- **Git & GitHub**: 브랜치, Pull Request(PR), 코드 리뷰, Issues, GitHub Pages, Releases (`v1.0`)

## 6. 이미지 출처 및 라이선스
- 이미지 출처: Canva (`canva.com`), Unsplash (`unsplash.com`)
- 프로젝트 라이선스: 저장소 루트의 `LICENSE` 파일 기준 적용

## 7. 기여 및 협업 방식
- 기능/페이지별로 브랜치를 나누어 작업한 뒤 Pull Request(PR)를 생성합니다.
- 팀원 간 코드 리뷰 및 승인을 거쳐 `main` 브랜치에 병합하며, 작업 진행 상황과 수정 사항은 Issues로 관리합니다.
