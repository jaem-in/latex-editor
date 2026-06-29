# LaTeX 수식 변환기 · LaTeX Equation Editor

LaTeX 수식을 입력하면 **실시간으로 렌더링**하고, 결과를 **이미지(PNG·SVG)나 코드로 내보내는** 웹 에디터입니다. 서버 없이 브라우저 안에서 모든 변환이 처리됩니다.

🔗 **라이브 데모:** https://jaem-in.github.io/latex-editor/

> 저장소 이름을 `latex-editor`로 만들면 위 주소가 됩니다. 다른 이름으로 만들면 `https://jaem-in.github.io/저장소이름/` 으로 바꿔주세요.

---

##  주요 기능

- **실시간 렌더링** — 입력과 동시에 수식이 화면에 표시
- **기호 팔레트** — 그리스 문자, 큰 연산자, 관계식, 화살표, 함수, 행렬·괄호를 카테고리별 버튼으로 제공. 클릭하면 커서 위치에 자동 삽입
- **다양한 내보내기**
  - PNG 다운로드 (2× / 4× / 8× 고해상도 선택)
  - SVG 다운로드 (벡터, 무손실 확대)
  - LaTeX 코드 복사
  - 이미지 태그(`data:` 내장 `<img>`) 복사 — 메일·문서 어디든 바로 붙여넣기
  - MathML 변환·복사
- **출력 옵션** — 글자색 변경, 배경 투명/흰색 선택
- **서버 불필요** — 정적 파일 하나로 동작, 외부 백엔드·API 의존성 없음

##  기술 스택

| 구분 | 사용 기술 |
|------|-----------|
| 렌더링 엔진 | MathJax 3 (SVG 출력) |
| 변환 | SVG → Canvas → PNG 클라이언트 사이드 변환 |
| UI | Vanilla JavaScript, CSS (의존성 없음) |
| 폰트 | Pretendard |

##  동작 원리

MathJax의 SVG 출력을 사용해 LaTeX를 벡터 그래픽으로 렌더링합니다. 이 SVG 하나로 미리보기·SVG 다운로드·MathML 변환을 모두 처리하고, PNG가 필요할 때는 SVG를 `<canvas>`에 그려 원하는 배율로 래스터화합니다. `fontCache: 'local'` 설정으로 각 SVG에 글리프 경로를 내장해, 내보낸 파일이 외부 폰트 없이 단독으로 동작하도록 했습니다.

##  사용 방법

별도 설치가 필요 없습니다.

- **온라인** — 위 라이브 데모 링크 접속
- **로컬** — `index.html` 파일을 다운로드해 브라우저에서 열기

##  라이선스

이 프로젝트 코드는 자유롭게 사용할 수 있습니다. 사용된 오픈소스 라이브러리:

- [MathJax](https://www.mathjax.org/) — Apache License 2.0
- [Pretendard](https://github.com/orioncactus/pretendard) — SIL Open Font License 1.1

---

Made by **[jaem](https://github.com/jaem-in)** · © 2026
