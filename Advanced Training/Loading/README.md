Here's the `lib/wait.ts` file:

```tsx
export function wait(ms: number): Promise<void> {
    return new Promise((resolve) => setTimeout(resolve, ms));
}
```

This is a simple utility that returns a Promise which resolves after the specified number of milliseconds, allowing you to simulate async delays (useful for testing Suspense boundaries, loading states, etc.).

`app\dashboard\page.tsx`

```tsx
import { ReactNode, Suspense } from "react";
import { wait } from "@/lib/wait";

export default function DashboardLayout({ children }: { children: ReactNode })
{
    return (
        <>
            <nav>Some random links</nav>
            {children}
            <Suspense fallback={<h2>Loading Users...</h2>}>
                <Users />
            </Suspense>
            <Suspense fallback={<h2>Loading Articles...</h2>}>
                <Articles />
            </Suspense>
        </>
    )
}

async function Users() {
    await wait(3000)
    return <h2>Users</h2>
}

async function Articles() {
    await wait(3000)
    return <h2>Articles</h2>
}
```