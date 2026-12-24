In Next.js Client Components, the recommended way to fetch data from `dog.ceo` is to use **SWR or React Query** (for client-side direct fetching), or to have a **Server Component initiate the request and pass the Promise to the Client Component for unwrapping with `use()`**. Do not use `await fetch()` directly in the Client Component body, as this will trigger an infinite loop.

### Option 1: Use SWR (Most Concise)

SWR is a data fetching library recommended by the Next.js official documentation, with built-in caching and revalidation.

```tsx
'use client'
import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then((r) => r.json())

export default function DogImage() {
  const { data, error, isLoading } = useSWR(
    'https://dog.ceo/api/breeds/image/random',
    fetcher
  )

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return (
    <div>
      <img src={data.message} alt="Random dog" width={300} />
      <p>Status: {data.status}</p>
    </div>
  )
}
```

### Option 2: useEffect + useState (No Dependencies)

If you don't want to introduce a library, you can use the standard React pattern. The key point is: **fetch must be placed inside `useEffect`, and the result must be stored in state**.

```tsx
'use client'
import { useEffect, useState } from 'react'

interface DogResponse {
  message: string
  status: string
}

export default function DogImage() {
  const [data, setData] = useState<DogResponse | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    fetch('https://dog.ceo/api/breeds/image/random')
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`)
        return res.json()
      })
      .then((json: DogResponse) => {
        setData(json)
        setLoading(false)
      })
      .catch((err) => {
        setError(err.message)
        setLoading(false)
      })
  }, []) // Empty dependency array, executes only once on mount

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>
  if (!data) return null

  return (
    <div>
      <img src={data.message} alt="Random dog" width={300} />
      <p>Status: {data.status}</p>
    </div>
  )
}
```

### Option 3: Server Component + `use()` Streaming (Official Recommended Pattern)

Fetch the data in the Server Component, pass the Promise to the Client Component, and unwrap it with React's `use()` API.

**Server Component** (`app/dog/page.tsx`):

```tsx
import { Suspense } from 'react'
import DogImage from './dog-image'

async function getDog() {
  const res = await fetch('https://dog.ceo/api/breeds/image/random')
  return res.json()
}

export default function Page() {
  const dogPromise = getDog() // Do not await, pass the Promise directly

  return (
    <Suspense fallback={<div>Loading dog...</div>}>
      <DogImage dogPromise={dogPromise} />
    </Suspense>
  )
}
```

**Client Component** (`app/dog/dog-image.tsx`):

```tsx
'use client'
import { use } from 'react'

interface DogResponse {
  message: string
  status: string
}

export default function DogImage({ dogPromise }: { dogPromise: Promise<DogResponse> }) {
  const dog = use(dogPromise) // Unwrap the Promise

  return (
    <div>
      <img src={dog.message} alt="Random dog" width={300} />
      <p>Status: {dog.status}</p>
    </div>
  )
}
```

### Key Pitfalls

**Do not write this in a Client Component**:

```tsx
// ❌ Error: will trigger infinite loop
'use client'
export default function DogImage() {
  const res = await fetch('https://dog.ceo/api/breeds/image/random') // Each render triggers a fetch
  const data = await res.json()
  return <img src={data.message} />
}
```

Client Components cannot be `async` functions, and `await` in the component body will re-execute on every render, causing an infinite loop. All asynchronous operations must be placed in `useEffect`, SWR, or the `use()` API.
