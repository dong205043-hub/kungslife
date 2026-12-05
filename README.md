# kungslife.com — 꿍스의 라이프

살림·생활 정보 사이트 `https://kungslife.com` 의 정적 소스입니다.
Cloudflare Pages가 이 저장소의 `main` 브랜치를 그대로 배포합니다. (빌드 과정 없음, 정적 파일 그대로 서비스)

## 구조

```
index.html                     홈
tips/index.html                살림정보 목록
tips/<slug>/index.html         개별 글
about.html                     사이트 소개
contact.html                   문의
privacy.html                   개인정보처리방침
robots.txt / sitemap.xml       검색엔진용
style.css / favicon.svg        공통 스타일·아이콘
404.html                       없는 페이지
```

## 글 추가하기

1. `tips/<영문-slug>/index.html` 을 만들고 기존 글의 머리말·구조를 그대로 복사해 내용만 바꿉니다.
2. `tips/index.html` 과 `index.html` 의 카드 목록에 링크를 추가합니다.
3. `sitemap.xml` 에 `<url>` 을 추가합니다. (`https://kungslife.com/tips/<slug>/`)
4. 커밋 후 `main` 에 푸시하면 Cloudflare Pages가 자동 배포합니다.

## 배포

- 호스팅: Cloudflare Pages (Git 연동, 빌드 명령 없음 / 출력 디렉터리 `.`)
- 도메인: `kungslife.com`, `www.kungslife.com`

문의: dong205043@gmail.com
