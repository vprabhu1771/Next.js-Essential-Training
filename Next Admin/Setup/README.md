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


#------

```bash
npx create-next-app@latest my-app --yes

cd my-app

code .
```

```
npx @premieroctet/next-admin-cli@latest init
```

```
prisma\schema.prisma
```

```
// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema

// Get a free hosted Postgres database in seconds: `npx create-db`

generator client {
  provider = "prisma-client"
  output   = "../app/generated/prisma"
  importFileExtension = "ts" // or "" depending on your bundler/tsconfig
}

datasource db {
  provider = "postgresql"
}

model Category {
  id    Int     @id @default(autoincrement())
  name String  @unique
}
```
```
npx @premieroctet/next-admin-cli@latest init
```

```bash
app\admin\[[...nextadmin]]\page.tsx
```

```tsx
import { Suspense } from "react";
import { PromisePageProps } from "@premieroctet/next-admin";
import { getNextAdminProps } from "@premieroctet/next-admin/appRouter";
import { NextAdmin } from "@premieroctet/next-admin/adapters/next";
import PageLoader from "@premieroctet/next-admin/pageLoader";
import { prisma } from "@/lib/prisma";
import "@/app/globals.css";

import options from "../../../nextAdminOptions";

export const instant = false;

export default async function AdminPage(props: PromisePageProps) {
  const params = await props.params;
  const searchParams = await props.searchParams;

  const nextAdminProps = await getNextAdminProps({
    params: params.nextadmin,
    searchParams,
    basePath: "/admin",
    apiBasePath: "/api/admin",
    prisma,
    options,
  });

  console.log("RESOURCES:", nextAdminProps.resources);

  return (
    <Suspense fallback={<PageLoader />}>
      <NextAdmin pageLoader={<PageLoader />} {...nextAdminProps} />
    </Suspense>
  );
}
```

```
node_modules\@premieroctet\next-admin\dist\utils\prisma-runtime.mjs
```

```mjs
import { Prisma } from "./../generated/prisma/client.mjs";
export { Prisma };
```

```
app\api\admin\[[...nextadmin]]\route.ts
```

```ts
import prisma from "../../../../prisma";
import { createHandler } from "@premieroctet/next-admin/appHandler";
import options from "../../../../nextAdminOptions";

const { run } = createHandler({
  apiBasePath: "/api/admin",
  prisma,
  options
});

export { run as DELETE, run as GET, run as POST };
```



4. Restart Next.js
```
rm -rf .next
npm run dev
```


