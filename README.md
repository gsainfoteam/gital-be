# Gital BE

수강 신청 및 시간표 관리 서비스를 위한 백엔드 API 서버입니다.
NestJS 프레임워크와 Drizzle ORM을 사용하여 구축되었습니다.

## 🛠 Tech Stack

- **Framework**: [NestJS](https://nestjs.com/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **ORM**: [Drizzle ORM](https://orm.drizzle.team/)
- **Database**: PostgreSQL
- **Package Manager**: npm

## 🚀 Features

### 사용자 관리 (Users)

- **회원 가입**: 새로운 사용자를 등록합니다.
  - `POST /users`

### 강의 및 수강 신청 (Courses)

- **강의 검색**: 키워드로 강의를 검색합니다.
  - `GET /courses?keyword=...`
- **수강 신청**: 특정 학기에 원하는 강의를 신청합니다.
  - `POST /courses/enroll`
- **내 시간표 조회**: 특정 학기에 본인이 신청한 강의 목록(시간표)을 조회합니다.
  - `GET /courses/my?userId=...&semester=...`

## 💾 Database Schema

주요 데이터 모델은 다음과 같습니다.

- **Users**: 사용자 정보 (`id`, `email`, `name`)
- **Courses**: 강의 정보 (`code`, `title`, `professor`, `credit` 등)
- **UserCourses**: 수강 신청 내역 (Users와 Courses의 연결 테이블, `semester`, `grade` 포함)

## 🏁 Getting Started

### 1. Prerequisites

이 프로젝트를 실행하기 위해서는 다음 소프트웨어가 설치되어 있어야 합니다.

- Node.js (LTS 권장)
- PostgreSQL Database

### 2. Installation

레포지토리를 클론하고 의존성을 설치합니다.

```bash
git clone <repository-url>
cd gital-be
npm install
```

### 3. Environment Setup

프로젝트 루트에 `.env` 파일을 생성하고 데이터베이스 연결 정보를 설정해야 합니다.

```bash
# .env
DATABASE_URL="postgres://user:password@localhost:5432/db_name"
```

### 4. Database Migration

Drizzle ORM을 사용하여 데이터베이스 스키마를 동기화합니다.

```bash
# 마이그레이션 파일 생성
npm run drizzle:generate

# 데이터베이스에 스키마 반영 (drizzle-kit push 등을 사용하는 경우)
# 프로젝트 설정에 따라 명령어가 다를 수 있으니 package.json을 확인하세요.
npx drizzle-kit push
```

_(참고: `package.json`에 별도의 마이그레이션 스크립트가 설정되어 있지 않다면 `npx drizzle-kit` 명령어를 직접 사용하거나 `scripts`에 추가하여 사용하세요.)_

### 5. Running the App

```bash
# development
npm run start

# watch mode (개발 모드)
npm run start:dev

# production mode
npm run start:prod
```

## 🧪 Testing

```bash
# unit tests
npm run test

# e2e tests
npm run test:e2e

# test coverage
npm run test:cov
```
