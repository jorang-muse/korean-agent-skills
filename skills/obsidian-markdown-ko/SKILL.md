---
name: obsidian-markdown-ko
description: 위키링크, 임베드, 콜아웃, 속성 등 Obsidian 전용 문법으로 Obsidian 마크다운 노트를 만들고 고칠 때 사용한다. 볼트 안의 .md 파일 작업에 쓴다.
---

# Obsidian 마크다운

유효한 Obsidian 플레이버 마크다운을 만들고 고치는 규칙이다. Obsidian은 CommonMark와 GFM에 위키링크, 임베드, 콜아웃, 속성, 주석 등의 문법을 더한다. 이 스킬은 Obsidian 전용 확장만 다룬다. 표준 마크다운(제목, 볼드, 이탤릭, 목록, 인용, 코드 블록, 표)은 아는 것으로 본다.

## 언제 쓰나

- Obsidian 볼트 안의 `.md` 파일을 만들거나 고칠 때.
- 사용자가 위키링크, 콜아웃, 프론트매터, 태그, 임베드, Obsidian 노트를 언급할 때.

## 핵심 규칙/절차

### 노트 만드는 절차

1. 파일 맨 위에 속성(title, tags, aliases)이 담긴 프론트매터를 더한다.
2. 구조는 표준 마크다운으로, Obsidian 전용 문법은 아래 규칙으로 본문을 쓴다.
3. 관련 노트는 위키링크(`[[노트]]`)로 잇는다. 볼트가 마크다운 링크를 쓰도록 설정됐으면 그쪽을 따른다. 외부 URL은 표준 마크다운 링크를 쓴다.
4. 다른 노트·이미지·PDF 내용은 `![[임베드]]` 문법으로 끼워 넣는다.
5. 강조할 정보는 `> [!타입]` 문법으로 콜아웃을 더한다.
6. Obsidian 읽기 보기에서 제대로 렌더링되는지 확인한다.

> 위키링크와 마크다운 링크 중 고를 때: 볼트 안 노트는 `[[위키링크]]`(Obsidian이 이름 변경을 자동 추적한다), 외부 URL은 `[텍스트](url)`를 쓴다. 단, 볼트가 마크다운 링크를 쓰도록 설정됐으면 그 설정을 따른다.

### 볼트 설정

파일을 직접 쓸 때는 볼트의 설정 폴더(`.obsidian`, 사용자가 바꿨으면 그 폴더) 설정을 따른다. 설정 파일은 읽기만 하고 고치지 않는다. 파일이나 키가 없으면 기본값이다.

- `app.json`의 `useMarkdownLinks`: `true`면 내부 링크가 확장자를 붙이고 공백을 `%20`으로 바꾼 마크다운 링크다(예: `[노트 이름](노트%20이름.md)`). 기본값 `false`면 위키링크다.
- `app.json`의 `newLinkFormat`: `shortest`(기본값)는 볼트 안에서 유일하면 파일 이름만, `relative`는 노트 기준 상대 경로, `absolute`는 볼트 루트 기준 경로를 쓴다.
- `app.json`의 `attachmentFolderPath`: 새 첨부 파일이 가는 곳. `/`(기본값)는 볼트 루트, `./`는 노트 폴더, `./Attachments`는 노트 폴더의 하위 폴더, 그 외는 볼트 루트 기준 폴더 경로다.
- `app.json`의 `newFileLocation`: 새 노트가 가는 곳. `root`(기본값), `current`(지금 노트 폴더), `folder`(`newFileFolderPath` 폴더).
- `templates.json`의 `folder`: 템플릿 폴더.
- `daily-notes.json`의 `folder`, `format`, `template`: 데일리 노트 폴더, 이름의 Moment.js 날짜 형식(기본값 `YYYY-MM-DD`, `YYYY/MM/YYYY-MM-DD`처럼 폴더 포함 가능), 템플릿.

### 내부 링크 (위키링크)

```markdown
[[노트 이름]]                    노트로 링크
[[노트 이름|표시 텍스트]]         표시 텍스트 지정
[[노트 이름#제목]]               제목으로 링크
[[노트 이름#^블록-id]]           블록으로 링크
[[#같은 노트의 제목]]            같은 노트 제목 링크
```

마크다운 표 안에서는 위키링크 별칭 파이프를 `[[노트\|별칭]]`으로 이스케이프해 표 셀 구분자로 해석되지 않게 한다. 표가 문단 뒤에 오면 위에 빈 줄을 둔다. 그러지 않으면 일반 텍스트로 렌더링된다.

링크는 `aliases` 속성이 아니라 파일 이름으로 해석된다. 별칭만 쓴 `[[별칭]]`은 풀리지 않은 채 남으므로, 별칭을 보여주려면 `[[노트|별칭]]`으로 쓴다.

블록 ID는 문단 끝에 `^블록-id`를 붙여 정의한다.

```markdown
이 문단은 링크 대상이 될 수 있다. ^내-블록-id
```

목록과 인용은 블록 ID를 블록 뒤 별도 줄에 둔다.

```markdown
> 인용 블록

^인용-id
```

### 임베드

위키링크 앞에 `!`를 붙이면 내용이 그 자리에 끼워진다.

```markdown
![[노트 이름]]                   노트 전체 임베드
![[노트 이름#제목]]              섹션 임베드
![[이미지.png]]                  이미지 임베드
![[이미지.png|300]]              너비 지정 이미지 임베드
![[문서.pdf#page=3]]             PDF 페이지 임베드
```

### 콜아웃

```markdown
> [!note]
> 기본 콜아웃.

> [!warning] 맞춤 제목
> 제목이 있는 콜아웃.

> [!faq]- 기본 접힘
> 접을 수 있는 콜아웃 (- 접힘, + 펼침).
```

자주 쓰는 타입: `note`, `tip`, `warning`, `info`, `example`, `quote`, `bug`, `danger`, `success`, `failure`, `question`, `abstract`, `todo`.

### 속성 (프론트매터)

```yaml
---
title: 내 노트
date: 2024-01-15
tags:
  - project
  - active
aliases:
  - 다른 이름
cssclasses:
  - custom-class
---
```

기본 속성: `tags`(검색 가능한 라벨), `aliases`(링크 제안에 나오는 다른 이름; 링크 자체는 여전히 파일 이름을 쓴다), `cssclasses`(스타일용 CSS 클래스).

### 태그

```markdown
#tag                    인라인 태그
#nested/tag             계층이 있는 중첩 태그
```

태그는 문자, 숫자, 밑줄, 하이픈, 슬래시를 담을 수 있지만 숫자가 아닌 문자를 최소 하나 포함해야 한다(`#1984`는 무효, `#1984book`은 유효). 공백에서 태그가 끝나므로 `#my tag`의 태그는 `#my`다. 태그는 프론트매터의 `tags` 속성으로도 정의할 수 있다.

### 주석

```markdown
보이는 텍스트 %%이건 숨겨진다%% 계속.

%%
이 블록 전체가 읽기 보기에서 숨겨진다.
%%
```

### Obsidian 전용 서식

```markdown
==강조 텍스트==                   하이라이트 문법
```

### 수식 (LaTeX)

```markdown
인라인: $e^{i\pi} + 1 = 0$

블록:
$$
\frac{a}{b} = c
$$
```

### 다이어그램 (Mermaid)

````markdown
```mermaid
graph TD
    A[시작] --> B{판단}
    B -->|예| C[한다]
    B -->|아니오| D[다른 것]
```
````

Mermaid 노드를 Obsidian 노트로 이으려면 `class 노드이름 internal-link;`를 더한다.

### 각주

```markdown
각주가 있는 텍스트[^1].

[^1]: 각주 내용.

인라인 각주.^[인라인이다.]
```

### 완성 예시

````markdown
---
title: 프로젝트 알파
date: 2024-01-15
tags:
  - project
  - active
status: in-progress
---

# 프로젝트 알파

이 프로젝트는 [[워크플로 개선]]을 목표로 한다.

> [!important] 핵심 마감
> 첫 마일스톤은 ==1월 30일==이다.

## 할 일

- [x] 초기 계획
- [ ] 개발 단계
  - [ ] 백엔드 구현
  - [ ] 프론트엔드 디자인

## 메모

알고리즘은 $O(n \log n)$ 정렬을 쓴다. 자세한 건 [[알고리즘 메모#정렬]] 참고.

![[아키텍처 다이어그램.png|600]]

[[회의 메모 2024-01-10#결정]]에서 검토함.
````

### 참고 링크

- [Obsidian 플레이버 마크다운](https://help.obsidian.md/obsidian-flavored-markdown)
- [내부 링크](https://help.obsidian.md/links)
- [파일 임베드](https://help.obsidian.md/embeds)
- [콜아웃](https://help.obsidian.md/callouts)
- [속성](https://help.obsidian.md/properties)

## 출처/라이선스

- 출처: [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)의 원본 스킬 파일(`SKILL.md`)을 한국어로 적응했다. 원본의 참조 파일 링크는 제거하고 Obsidian 공식 도움말 링크로 대체했다. 이 파일은 마크다운 지침만 담는다.
- 보안 점검: 원본은 NVIDIA SkillSpector `--no-llm` 스캔(2026-12-30) score 0, LOW, SAFE, findings 0. 적응본은 재스캔 0/SAFE (issues 0).
- 라이선스: MIT License, Copyright (c) 2026 Steph Ango (@kepano). 이 적응본도 MIT로 배포한다.
