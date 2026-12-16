# Goyo Commons (고요 커먼즈)

> **Independent Civic & Ecological Research Lab · Seoul, South Korea**  
> 포트폴리오 아카이브 & 사변적 에디토리얼(블로그) 웹사이트

## 구조
- `index.html` — 메인 사이트 (KR/EN 언어 전환, Works 필터, 마크다운 에디토리얼 리더)
- `data/projects.json` — 연구·프로토타입 아카이브 목록
- `data/posts.json` — 에디토리얼(블로그) 인덱스
- `posts/*.md` — 마크다운 에세이 본문

## GitHub에서 글·프로젝트 추가하기 (빌드 불필요!)
1. **새 에디토리얼(블로그 글) 발행**:
   - `posts/04-새글제목.md` 마크다운 파일 생성
   - `data/posts.json` 맨 위에 항목 1개 추가 → 커밋하면 30초 내 자동 반영
2. **새 프로젝트 추가**:
   - `data/projects.json` 맨 위에 항목 1개 추가 → 커밋

## 무료 도메인 연결 방법 (GitHub Pages)
1. GitHub 레포 `Settings` → `Pages` → Source: `Deploy from a branch` (`main` / `/ (root)`) 설정
2. 무료 도메인(예: `goyocommons.is-a.dev`, `goyocommons.eu.org` 등) 또는 개인 도메인 DNS에 CNAME(`bi0philia.github.io`) 연결 후, Pages의 `Custom domain`에 입력하면 `CNAME` 파일이 자동 생성됩니다.
