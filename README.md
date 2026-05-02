# My Profile Site - 조익(dreamik)

조익의 포트폴리오 웹사이트입니다. HTML, CSS, JavaScript를 사용하여 반응형 포트폴리오 사이트를 구현했습니다.

## 📋 개요

풀스택 개발자를 지향하는 조익의 개인 포트폴리오 사이트로, 다음 정보를 담고 있습니다:

- **소개**: 개인 소개 및 프로필
- **기술 스택**: Frontend, Backend, Database, Testing 기술 목록
- **프로젝트**: 주요 프로젝트 및 포트폴리오
- **연락처**: 이메일 및 GitHub 연동

## 🎨 특징

### 반응형 디자인
- 모든 기기(모바일, 태블릿, 데스크톱)에서 최적화된 UI/UX
- Tailwind CSS를 통한 효율적인 스타일링

### 인터랙티브 요소
- 스크롤 애니메이션 (Intersection Observer 활용)
- 부드러운 페이드인/슬라이드인 효과
- 호버 효과 및 마우스 인터랙션
- 모바일 메뉴 토글 기능

### 모던 UI/UX
- 다크 테마 (검은색 배경 + 녹색 액센트)
- Font Awesome 아이콘 라이브러리 통합
- Devicon으로 기술 스택 시각화
- 부드러운 스크롤 네비게이션

## 🛠️ 기술 스택

### Frontend
- **HTML5**: 시맨틱 마크업
- **CSS3**: Tailwind CSS 유틸리티 프레임워크
- **JavaScript**: 바닐라 JS (ES6+)
- **라이브러리**:
  - Tailwind CSS (스타일링)
  - Font Awesome (아이콘)
  - Devicon (기술 아이콘)

### 소개하는 기술
- **Frontend**: HTML, CSS, JavaScript, React, Vue
- **Backend**: Java, Python, Spring
- **Database**: Oracle, MariaDB, MySQL
- **Testing**: Jest

## 📁 파일 구조

```
my-profile-site/
├── index.html       # 메인 HTML 파일 (전체 컨텐츠 포함)
├── README.md        # 프로젝트 설명 (이 파일)
└── .gitignore       # Git 무시 파일 목록
```

## 🚀 실행 방법

### 브라우저에서 직접 열기
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

### 로컬 개발 서버 (자동 새로고침)
```bash
# Python 3 사용
python -m http.server 8000

# 그 후 브라우저에서 http://localhost:8000 방문
```

## 📝 커스터마이제이션

### 개인 정보 수정
`index.html`에서 다음 부분을 수정하세요:

1. **이름과 직책**
   - 라인 154-157: 메인 타이틀

2. **프로필 설명**
   - 라인 158-160, 197-203: 소개 텍스트

3. **연락처**
   - 라인 401-402: 이메일 주소
   - 라인 412-413: GitHub 주소

4. **프로젝트 정보**
   - 라인 310-384: 프로젝트 카드들

5. **기술 스택**
   - 라인 228-301: 기술 목록 (추가/제거 가능)

## 🎯 주요 기능

### 네비게이션
- 고정된 상단 네비게이션 바
- 데스크톱/모바일 반응형 메뉴
- 스크롤 감지 네비게이션 스타일 변경

### 섹션
1. **Hero Section**: 첫 인상을 주는 시작 섹션
2. **About**: 개인 소개 및 프로필
3. **Skills**: 기술 스택 (카테고리별)
4. **Projects**: 프로젝트 포트폴리오
5. **Contact**: 연락처 정보 및 메시지 폼

### 상호작용
- 부드러운 스크롤 네비게이션
- 섹션 진입 시 애니메이션 효과
- "맨 위로" 버튼
- 폼 제출 기능

## 📱 반응형 브레이크포인트

- **모바일**: < 768px (sm)
- **태블릿**: 768px - 1024px (md)
- **데스크톱**: > 1024px (lg)

## ✨ 애니메이션 효과

- `fadeInUp`: 아래에서 위로 페이드인
- `slideInDown`: 위에서 아래로 슬라이드
- `pulse-glow`: 녹색 글로우 펄스 효과
- `hover` 효과: 카드 및 요소 호버 시 스케일 및 색상 변화

## 📄 라이선스

이 프로젝트는 개인 포트폴리오 용도입니다.

## 📧 연락처

- **이메일**: dream-ik89@naver.com
- **GitHub**: https://github.com/cheerdearhere

---

**마지막 업데이트**: 2024년
