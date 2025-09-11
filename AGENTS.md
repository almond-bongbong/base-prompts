### 목적

코딩 에이전트가 본 프로젝트의 구조와 스타일을 일관되게 유지하며 안전하게 코드를 작성할 수 있도록 하는 가이드입니다. 실제 코드 패턴을 기준으로 정리했습니다.

### 핵심 스택 및 러ntime

- **Next.js 15 (App Router)**, **React 19**, **TypeScript (strict)**
- **Prisma** (DB), **TanStack React Query** (클라이언트 캐시), **jose/bcrypt** (인증), **dayjs** (시간), **Sass Modules** (스타일)
- Node >= 20, Path Alias: `@/*` → `./src/*`

### 상시 적용 문구/스타일 원칙 (서비스 카피)

- **Clear**: 한 번에 이해되는 쉬운 문장
- **Concise**: 꼭 필요한 내용만 간결하게
- **Casual**: 친근한 어투, 어려운 용어 지양
- **Respect**: 과장·미끼 금지, 진실하고 존중하는 표현
- **Emotional**: 사용자 감정에 공감하는 메시지

### 디렉터리 구조 규칙

- 최상위 주요 경로

```
src/
  app/                # 라우트, 레이아웃, 페이지, API route handlers
  assets/             # 사전/이미지 등 빌드 타임 자원
  components/         # 재사용 UI 컴포넌트 (SCSS Module 동반)
  features/           # 도메인별 액션/쿼리/타입/캐시
  hooks/              # 공용 훅
  providers/          # 컨텍스트/전역 프로바이더
  shared/             # 공용 유틸, prisma, styles, images, types, validation 등
  constants/          # 상수 (메타 등)
```

- 파일/폴더 네이밍: 폴더는 주로 **kebab-case**, 컴포넌트는 폴더 단위로 `index.tsx` + `component-name.module.scss` 페어 구성
- 절대 경로 import: `@/` 사용 (tsconfig `paths`)

### 라우팅 & 레이아웃

- 언어 분기: `src/app/[locale]` (지원 언어: `ko|en|ja`)
- 그룹 레이아웃: `(basic)`, `(basic-ad)` 등으로 시각/광고 배치가 다른 레이아웃을 분리
- 상단 루트 레이아웃: `src/app/[locale]/layout.tsx`에서 Provider 트리를 구성하고 `generateMetadata`로 언어별 메타 태우기
- 페이지 딕셔너리: 각 세그먼트 하위 `_dictionaries` 폴더에서 로드

### i18n 규칙

- `i18n.config.ts`의 `locales`/`defaultLocale` 준수
- 공통 문구: `src/assets/dictionaries` + `CommonDictionaryProvider`
- 페이지/세그먼트 전용 문구: 해당 라우트의 `_dictionaries`
- 문구 작성은 상시 적용 원칙(Clear/Concise/Casual/Respect/Emotional) 준수

### 스타일 가이드 (Sass Modules)

- 스타일은 **반드시 class 기반**으로 정의하고 파일명은 `*.module.scss`
- **class name은 snake_case**로 작성 (예: `container`, `content_title`)
- 전역 값은 `src/app/globals.scss`의 CSS 변수 사용 (색상, 폰트, 레이아웃 단위)
- 반응형 기준: 1200px, 768px 브레이크포인트 사용 패턴 존재 (`pc_only`, `mobile_only` 등 클래스)
- 클래스 머지는 `src/shared/styles`의 `cx(...classNames)` 사용
- 인라인 스타일 지양, 모듈 SCSS로 관리

### 컴포넌트 규칙

- 폴더 단위 컴포넌트: `ComponentName/ index.tsx + component-name.module.scss`
- `Props`는 파일 상단에 `interface Props`로 선언, 명확한 이름/타입 사용
- 클라이언트 전용일 때만 `'use client'` 사용 (예: 라우터/상태/이벤트 활용)
- 접근성: `alt` 텍스트, 스크린리더용 `blind` 클래스 활용
- 링크: 내부는 커스텀 `Link` 컴포넌트 사용, 이미지 최적화는 `next/image`

### 도메인 계층 (features)

- 파일 접미사 규칙
  - `*.action.ts`: 서버 액션 (반드시 `'use server'` 선언) 및 Prisma 접근
  - `*.query.ts`: 클라이언트쿼리/훅 (React Query 연계)
  - `*.type.ts`: 도메인 타입 정의
  - `*.const.ts`: 도메인 상수
  - `*.cache.ts`: 서버사이드 캐시/메모이제이션 레이어
- 서버 액션에서는 `src/shared/prisma`의 싱글톤 PrismaClient만 사용
- 다국어 데이터는 `SupportedLocale` 기준으로 변환하여 반환 (번역 레코드 매핑 패턴 유지)

### API Route 규칙 (Next Route Handlers)

- 경로: `src/app/api/.../route.ts`
- 메서드: `export async function GET|POST|PUT|DELETE|OPTIONS`
- CORS: `OPTIONS` 핸들러 제공 권장
- 관리자 엔드포인트: `/api/admin/*`는 `src/middleware.ts`로 보호됨
  - `Authorization: Bearer <JWT>` 필수, `AccountRole.ADMIN`만 허용
  - 예외(비인증 허용): `/api/admin/login`만 `EXCLUDED_ROUTES`에 등록됨

### 인증

- 로그인: `features/login/login.action.ts` → bcrypt 검증 → `createToken`(jose) 발급
- 토큰 검증: `features/auth/auth.action.ts`의 `verify/verifyMe/getMe`
- 환경 변수: `JWT_SECRET` 필요, 클라이언트로 노출 금지

### 메타/SEO

- 기본 메타는 `src/constants/meta.ts`의 상수 사용
- `generateMetadata`에서 언어별 메타 구성 및 아이콘/매니페스트 설정

### 공용 유틸/Provider

- Provider 트리(언어별 레이아웃): `CommonDictionaryProvider` → `QueryProvider` → `ToastProvider` → `NProgressProvider`
- 스타일 유틸: `cx`로 클래스 병합
- 이미지: `shared/images`의 `getCdnImageUrl` 사용, `CDN_IMAGE_TYPE` 준수
- 훅: `use-device-size`, `use-isomorphic-layout-effect` 등 공용 훅 우선 사용

### TypeScript 코드 스타일

- `strict` 준수, `any` 금지, 추론 가능한 로컬 변수에는 과한 주석/타입 지양
- 공개 API/컴포넌트 Props/서버 액션 반환값은 **명시적 타입** 선언
- 가드/얼리 리턴 활용, 2~3단계 이상 중첩 지양
- 예외는 의미 있게 처리하고, **catch 후 무시 금지**
- 네이밍: 의미 있는 전체 단어 사용 (`getRestaurantContentListAction`, `increaseRestaurantContentViewAction` 패턴)
- import 정렬: Prettier + sort-imports 플러그인 설정 준수

### 스타일/문구 작성 체크리스트

- [ ] SCSS는 `*.module.scss`, 클래스는 snake_case
- [ ] 전역 토큰/변수 재사용 (색상, 폰트, 그림자, 높이)
- [ ] UI 문구는 Clear/Concise/Casual/Respect/Emotional 원칙 준수
- [ ] 접근성: 대체 텍스트/`blind` 텍스트 제공

### 라우트/기능 추가 체크리스트

- [ ] 기능 폴더를 `features/<domain>`에 만들고 `*.action.ts|*.query.ts|*.type.ts`로 분리
- [ ] 서버 로직은 `'use server'` + `shared/prisma` 적용, 환경변수 사용 시 서버 전용으로 한정
- [ ] API 라우트가 관리자 범주면 `/api/admin/*` 경로 사용 및 미들웨어 통과 확인
- [ ] 페이지는 `src/app/[locale]/...` 아래 배치, 필요한 경우 `(group)` 레이아웃 활용
- [ ] 딕셔너리 문구는 해당 세그먼트 `_dictionaries` 또는 `assets/dictionaries`에 추가
- [ ] 메타는 `generateMetadata` 혹은 기존 상수 재사용

### 금지/주의사항

- 서버 비밀키/DB 접근 로직을 클라이언트 컴포넌트에 두지 말 것
- 인라인 스타일 남용 금지, 모듈 SCSS로 통일
- `EXCLUDED_ROUTES`에 인증 우회 경로를 임의로 추가하지 말 것(보안 검토 필수)
- 긴 함수는 역할 단위로 분리, 중복 로직은 `shared/*`로 이동

### 예시: 새 컴포넌트 추가

```
components/
  my-widget/
    index.tsx
    my-widget.module.scss
```

- `index.tsx`: Props 정의 → 접근성 고려 → `styles` + `cx`로 클래스 적용
- `my-widget.module.scss`: snake_case 클래스, 전역 변수 재사용

### 예시: 관리자 API 추가

```
src/app/api/admin/example/route.ts
```

- `OPTIONS` 응답 포함(CORS), `Authorization: Bearer` 검증은 미들웨어에 위임
- 비인증 필요 시에만 `EXCLUDED_ROUTES` 추가(원칙적으로 금지)

### 운영

- Node 20+, Yarn 1.x, `postinstall: prisma generate`
- 빌드: `yarn build`, 실행: `yarn start`, 개발: `yarn dev`

이 문서는 초안입니다. 실제 패턴과 어긋나는 점이 보이면 본문을 우선 수정하고, 코드도 함께 정리하세요.
