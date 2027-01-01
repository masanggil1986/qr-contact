# 명함 QR 코드 생성기 (qrcard.lunary.ai.kr)

SvelteKit 3 + Tailwind, `adapter-static`. 서버 기능이 없는 정적 사이트이고 nginx가 파일만 서빙한다.

## 명령

| 할 일                | 명령                |
| -------------------- | ------------------- |
| 개발 서버            | `bun run dev`       |
| 단위·컴포넌트 테스트 | `bun run test:unit` |
| 브라우저 흐름 테스트 | `bun run test:e2e`  |
| 배포 전 전체 검사    | `bun run verify`    |
| 형식 맞추기          | `bun run format`    |

Node·npm·npx는 쓰지 않는다. `bunfig.toml`이 vite·vitest 같은 도구도 Bun으로 돌린다.
TypeScript는 `typescript-eslint`가 7을 지원할 때까지 6에 둔다.

## 배포

- `main`에 들어가면 GitHub Actions가 빌드해서 바로 배포한다. 러너는 테스트하지 않는다.
- **배포 직전에 로컬에서 `bun run verify`를 통과시킨다.** 개발 중에는 바꾼 로직의 테스트만 돌린다.
  - `main`에 직접 push: `.githooks/pre-push`가 자동으로 돌린다. `--no-verify`로 건너뛰지 않는다.
  - PR 병합: 훅이 돌지 않는다. PR 브랜치에 최신 `main`을 합친 상태에서 직접 돌리고, 실패하면 병합하지 않는다.

## 지킬 것

- 입력한 연락처는 브라우저 밖으로 보내지 않는다.
