# Radar Engineering Wiki

mmWave Radar · RF Engineering · PCB · Antenna · Signal Processing 기술 노트를 정리하는 한국어 개인 위키입니다.

- **저장소:** https://github.com/taejude/radar-engineering
- **예상 공개 주소:** https://taejude.github.io/radar-engineering/
- **엔진:** Quartz v4.5.2 (빌드 시 고정된 버전 설치)
- **노트:** `content/**/*.md`
- **템플릿:** `templates/`

## GitHub Pages 처음 설정

1. 이 저장소의 **Settings → Pages**로 들어갑니다.
2. **Build and deployment → Source**를 **GitHub Actions**로 바꿉니다.
3. **Actions**에서 `Deploy Radar Engineering Wiki` 실행 결과를 확인합니다.
4. 필요하면 **Run workflow**로 수동 실행합니다.

성공한 뒤에는 `https://taejude.github.io/radar-engineering/`에서 볼 수 있습니다.

## 노트 추가와 수정

GitHub 저장소의 `content/` 아래 해당 카테고리로 들어가 Markdown 문서를 편집하거나 새로 만듭니다. `main`에 커밋하면 GitHub Pages에 자동 반영되도록 설정했습니다. ChatGPT와 협업할 때는 '기존 S-Parameters 문서에 VSWR 설명을 추가해줘'라고 요청해도 됩니다.

## 구조

- `content/`: 웹사이트에 공개되는 학습 노트
- `templates/`: 개념, 논문, 프로젝트 템플릿
- `quartz.config.ts`: 한글 UI 설정, 테마, LaTeX
- `quartz.layout.ts`: 검색, 사이드바, 그래프, 백링크
- `quartz/styles/custom.scss`: 시각 스타일
- `.github/workflows/deploy.yml`: 자동 빌드 및 배포

## 로컬 미리보기 (선택)

Node.js 22가 설치된 환경에서 저장소 루트에서 다음을 실행할 수 있습니다.

```bash
git clone --depth 1 --branch v4.5.2 https://github.com/jackyzha0/quartz.git .quartz-engine
cp quartz.config.ts quartz.layout.ts .quartz-engine/
cp quartz/styles/custom.scss .quartz-engine/quartz/styles/custom.scss
rm -rf .quartz-engine/content
cp -R content .quartz-engine/content
cd .quartz-engine
npm ci
npx quartz build --serve
```

Windows에서는 Git Bash 또는 WSL에서 위 명령을 실행합니다.

**주의:** 이 저장소는 공개 상태입니다. 회사 자료, 미공개 연구 데이터, 개인 정보, 저작권 있는 교재나 논문 PDF 전문은 올리지 마세요. 학습 노트는 초안이며 실제 설계 전에 식의 가정과 출처를 점검하세요.
