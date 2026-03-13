# IMI Workspace Starter

Claude Code와 함께 사용하는 개인 워크스페이스 템플릿입니다.

---

## 시작하기

### 1. 이 레포를 clone

```bash
git clone https://github.com/tenbillion-dev/imi-workspace-starter.git my-workspace
cd my-workspace
```

### 2. Claude Code 설치

```bash
npm install -g @anthropic-ai/claude-code
```

### 3. Claude Code 실행

```bash
claude
```

### 4. 초기 설정

Claude Code 실행 후 아래 입력:

```
/setup-workspace
```

대화형으로 CLAUDE.md를 커스터마이징합니다.

---

## GitHub 연동 (내 저장소로 변경)

clone한 레포를 본인 GitHub 계정에 연결하려면:

### 방법 1: 새 레포 만들어서 연결

1. GitHub에서 새 레포 생성 (예: `my-workspace`)
2. remote 변경:

```bash
git remote set-url origin https://github.com/내계정/my-workspace.git
git push -u origin main
```

### 방법 2: fork 사용

1. 이 레포를 GitHub에서 Fork
2. fork된 레포를 clone

```bash
git clone https://github.com/내계정/imi-workspace-starter.git my-workspace
```

---

## 폴더 구조

```
my-workspace/
├── 00-inbox/           # 빠른 캡처 (임시 보관)
├── 00-system/          # 시스템 설정
│   ├── 01-templates/   # 노트 템플릿
│   ├── 02-scripts/     # 유틸리티 스크립트
│   └── 03-guides/      # 가이드 문서
├── 10-projects/        # 활성 프로젝트
├── 20-operations/      # 운영 업무
├── 30-knowledge/       # 지식 아카이브
├── 40-personal/        # 개인 기록
│   ├── 41-daily/       # Daily Notes
│   └── 46-todos/       # 할 일 관리
├── 50-resources/       # 참고 자료
├── 90-archive/         # 완료된 프로젝트
├── .claude/            # Claude Code 설정
│   ├── commands/       # 슬래시 커맨드
│   ├── skills/         # 스킬 (자동화)
│   ├── agents/         # 서브에이전트
│   └── 00-plans/       # 작업 계획
├── CLAUDE.md           # Claude 컨텍스트 (핵심!)
└── README.md
```

---

## CLAUDE.md란?

Claude Code가 대화 시작할 때 자동으로 읽는 파일입니다.

여기에 적으면 좋은 것들:
- 본인 역할/직업
- 자주 하는 업무
- 작업 규칙 (선호하는 방식)
- 프로젝트 현황
- 연동 서비스 정보

---

## 커스터마이징

### 슬래시 커맨드 추가

`.claude/commands/` 에 마크다운 파일 생성:

```markdown
---
description: 커맨드 설명
---

# 커맨드 이름

여기에 Claude에게 줄 지시사항 작성
```

### 스킬 추가

`.claude/skills/스킬명/` 폴더 생성 후 `SKILL.md` 작성:

```markdown
---
name: 스킬이름
description: 스킬 설명 (트리거 키워드 포함)
---

# 스킬 워크플로우

여기에 자동화할 작업 흐름 작성
```
