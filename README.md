# 개발자 포트폴리오 (my-profile-site)

풀스택 개발자를 위한 1페이지 반응형 프로필 웹사이트입니다. 별도의 빌드 과정 없이 단일 HTML 파일로 동작합니다.

## ✨ 특징

- **단일 파일 구성** — `index.html` 하나로 완결되는 정적 사이트
- **반응형 디자인** — 데스크톱/모바일 모두 대응 (모바일 햄버거 메뉴 포함)
- **부드러운 인터랙션** — 스크롤 시 등장 애니메이션(Fade-in/Fade-up), 부드러운 앵커 스크롤, 스크롤 연동 내비게이션 바
- **따뜻한 다크 테마** — 오렌지 계열 포인트 컬러

## 🧩 섹션 구성

| 섹션 | 내용 |
| --- | --- |
| Hero | 이름·직무·소개와 주요 CTA 버튼 |
| About | 자기소개 및 경력 통계 |
| Skills | Frontend / Backend / Tools 기술 스택 |
| Projects | 대표 프로젝트 카드 |
| Contact | 이메일·소셜 링크 및 문의 폼 |

## 🛠 기술 스택

- HTML5
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- Vanilla JavaScript (IntersectionObserver 기반 애니메이션)

## 🚀 실행 방법

별도 설치가 필요 없습니다. 저장소를 클론한 뒤 `index.html`을 브라우저에서 열면 됩니다.

```bash
git clone https://github.com/moonhb4901/my-profile-site.git
cd my-profile-site
open index.html        # macOS
```

로컬 서버로 실행하려면:

```bash
python3 -m http.server 8000
# http://localhost:8000 접속
```

## 📝 커스터마이징

`index.html`에서 다음 항목을 수정하세요.

- 이름·직무·소개 문구
- 프로필 이미지 (`profile.jpg`)
- 기술 스택 및 숙련도
- 프로젝트 카드 내용과 링크
- 연락처(이메일, GitHub, LinkedIn)

## 📄 라이선스

개인 포트폴리오 용도로 자유롭게 사용 및 수정할 수 있습니다.
