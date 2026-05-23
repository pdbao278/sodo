# Mind Map Builder — Agent Instructions

## Project Overview
Mind Map Builder là ứng dụng web cho phép user tổ chức ý tưởng dưới dạng bản đồ tư duy:
- Mỗi user sở hữu nhiều **Project**.
- Mỗi Project chứa một hoặc nhiều **Mind Map**.
- Mỗi Mind Map gồm nhiều **Node** liên kết với nhau qua **Edge** có hướng (predecessor → successor).
- Mỗi Node có `title`, `body`, vị trí `(posX, posY)`, `color`, và hai cờ hiển thị `isHidden` / `bodyHidden`.
- Đồ thị trong mỗi Mind Map là **DAG** (no cycle, no self-loop, no duplicate edges).


## Repository Layout (Monorepo — npm workspaces)

```
sodotuduy/
├── apps/
│   ├── frontend/             # Frontend — Next.js 16+ (App Router, chỉ UI)
│   └── backend/              # Backend — Express + TypeScript
├── packages/
│   ├── shared/               # Types + Zod schemas dùng chung FE & BE
│   └── db/                   # Drizzle schema, migrations, repositories, client
├── package.json              # workspaces root
└── tsconfig.base.json
```


## Tech Stack (KHÔNG ĐƯỢC thay đổi trừ khi có justification rõ ràng)

### Frontend (`apps/frontend`)
- **Framework & UI**: Next.js 16+ (App Router), Tailwind CSS, React 19+
- **Canvas & Fetching**: React Flow (`@xyflow/react@^12`), TanStack Query v5
- **State**: Zustand (client UI)

### Backend (`apps/backend`)
- **Runtime & API**: Node.js 20+, Express 4.x + TypeScript
- **Database & ORM**: Neon (Serverless PostgreSQL) + Drizzle ORM
- **Auth & Security**: Custom session-based cookie, argon2 password hash, Upstash Redis rate limiting

### Shared (`packages/shared` & `packages/db`)
- **Shared**: Zod schemas, branded UUIDs, and common types
- **DB**: Drizzle schema, migrations, repositories

### DevOps
- **CI/CD**: GitHub Actions
- **Hosting**: FE trên Vercel, BE trên Vercel, DB trên Neon.tech (project + branches per env)


## Git & Commit Rules
- KHÔNG tự commit và push.
- Khi user yêu cầu commit, stage file cụ thể (không dùng `git add .`).
- Branch mới cho mỗi feature; không push thẳng `main` / `master`.
- PR title ngắn gọn (<70 ký tự); description gồm summary, test, blocked features.
