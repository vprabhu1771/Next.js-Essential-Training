`.env`
```env
DATABASE_URL="postgresql://postgres:root@localhost:5432/admin-demo?connect_timeout=10"
```

#
```
npm install prisma@prev @types/pg --save-dev
npm install @prisma/client@7 @prisma/adapter-pg pg dotenv
```

## Install the PostgreSQL adapter
```
npm install @prisma/adapter-pg pg
```

## Install Next Admin
```
npx @premieroctet/next-admin-cli@latest init
```

#
```
npx prisma

npx prisma init

npx prisma migrate dev --name init

npx prisma generate
```

`prisma\schema.prisma`
```prisma
// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema

// Get a free hosted Postgres database in seconds: `npx create-db`
generator client {
  // provider = "prisma-client"
  // output   = "../app/generated/prisma"
  // importFileExtension = "ts" // or "" depending on your bundler/tsconfig
  provider = "prisma-client-js"
  output = "../src/generated/prisma" // keep your current output path
  importFileExtension = ""
}

generator nextAdmin {
  provider = "next-admin-generator-prisma"
}

datasource db {
  provider = "postgresql"
}


model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  name  String?
}

model Brand {
  id    Int     @id @default(autoincrement())
  name String  @unique
}

model Category {
  id    Int     @id @default(autoincrement())
  name String  @unique
}
```

`app\globals.css`

```css
@import "tailwindcss";

@import "@premieroctet/next-admin/theme";
@source "../node_modules/@premieroctet/next-admin/dist/**/*.{js,ts,jsx,tsx}";
```

`project_root/prisma.ts`

```ts
// import { PrismaClient } from "@prisma/client";

// const globalForPrisma = global as unknown as { prisma: PrismaClient };

// const prisma =
//   globalForPrisma.prisma ||
//   new PrismaClient();

// export default prisma;

// if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;

// import { PrismaClient } from '@/app/generated/prisma/client';

import { PrismaClient } from "./src/generated/prisma/client";
import { PrismaPg } from '@prisma/adapter-pg';

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;

export default prisma;
```


# Restart Server
```bash
npm run dev
```
