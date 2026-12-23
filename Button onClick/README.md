In `next.config.ts`, you need to add `allowedDevOrigins` and include your LAN IP (hostname only, without protocol or port).

### Configuration Example

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  allowedDevOrigins: ["192.168.1.211"],
};

export default nextConfig;
```

After saving, **restart the `next dev` server** for the configuration to take effect.

`app\page.tsx`

```tsx
"use client";
import { useState, useEffect } from "react";

export default function Home() {

    console.log("component rendered"); // Check browser console, not terminal

    const [text, setText] = useState('')

    useEffect(() => {
        console.log("client mounted"); // Only appears in browser console
    }, []);

    const generate = () => {
        console.log('clicked');
        alert("clicked");
    };

  return (
    <div className="flex flex-col flex-1 items-center justify-center bg-zinc-50 font-sans dark:bg-black">

        <button
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
            onClick={generate}>
            Button
        </button>
    </div>
  );
}
```
