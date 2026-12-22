`prisma\schema.prisma`

```prisma
// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema

// Get a free hosted Postgres database in seconds: `npx create-db`

generator client {
  provider = "prisma-client"
  output   = "../app/generated/prisma"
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
app\api\category\route.ts
```

```tsx
import { NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';

export async function GET() {
  const category = await prisma.category.findMany();
//   const category = [];
  return NextResponse.json({ message: 'Success', data: category }, { status: 200 });
}

export async function POST(request: Request) {
  const body = await request.json();
  const brand = await prisma.brands.create({
    data: { name: body.name },
  });
  return NextResponse.json({ message: 'Created', data: brand }, { status: 201 });
}
```


```
app\category\page.tsx
```

```tsx

import { AppSidebar } from "@/components/app-sidebar"
import { SiteHeader } from "@/components/site-header"
import {
  SidebarInset,
  SidebarProvider,
} from "@/components/ui/sidebar"

import { Category } from "@/components/category-data-table"

async function getCategories(): Promise<Category[]> {
  const response = await fetch(
    "http://192.168.1.211:3000/api/category",
    { cache: "no-store" }
  )

  if (!response.ok) {
    throw new Error("Failed to fetch categories")
  }

  const result = await response.json()
  return result.data || []
}

export default async function Page() {
  const data = await getCategories()

  return (
    <SidebarProvider>
      <AppSidebar variant="inset" />

      <SidebarInset>
        <SiteHeader name="Category" />

        <div className="flex flex-1 flex-col gap-4 p-4">

          <div className="rounded-md border bg-white shadow-sm">

            <div className="flex items-center justify-between border-b p-4">
              <h2 className="text-lg font-semibold">
                Category List
              </h2>

              <span className="text-sm text-gray-500">
                Total: {data.length}
              </span>
            </div>

            <div className="overflow-x-auto">
              <table className="w-full border-collapse text-sm">

                <thead className="bg-gray-100">
                  <tr>
                    <th className="border-b px-4 py-3 text-left font-semibold">
                      #
                    </th>

                    <th className="border-b px-4 py-3 text-left font-semibold">
                      Category Name
                    </th>

                    <th className="border-b px-4 py-3 text-left font-semibold">
                      Status
                    </th>

                    <th className="border-b px-4 py-3 text-center font-semibold">
                      Action
                    </th>
                  </tr>
                </thead>

                <tbody>
                  {data.length > 0 ? (
                    data.map((category, index) => (
                      <tr
                        key={category.id}
                        className="hover:bg-gray-50"
                      >
                        <td className="border-b px-4 py-3">
                          {index + 1}
                        </td>

                        <td className="border-b px-4 py-3">
                          {category.name}
                        </td>

                        <td className="border-b px-4 py-3">
                          <span className="rounded-full bg-green-100 px-2 py-1 text-xs font-medium text-green-700">
                            Active
                          </span>
                        </td>

                        <td className="border-b px-4 py-3 text-center">
                          <button className="mr-2 rounded bg-blue-500 px-3 py-1 text-white hover:bg-blue-600">
                            Edit
                          </button>

                          <button className="rounded bg-red-500 px-3 py-1 text-white hover:bg-red-600">
                            Delete
                          </button>
                        </td>
                      </tr>
                    ))
                  ) : (
                    <tr>
                      <td
                        colSpan={4}
                        className="px-4 py-8 text-center text-gray-500"
                      >
                        No categories found.
                      </td>
                    </tr>
                  )}
                </tbody>

              </table>
            </div>

          </div>

        </div>
      </SidebarInset>
    </SidebarProvider>
  )
}
```
