```
https://www.npmjs.com/package/qrcode
```

```
npm i qrcode
```


`app\qr\page.tsx`

```tsx
"use client"; // Required for useState in Next.js App Router

import { useState } from "react";
import QRCode from "qrcode";

export default function Home() {
  const [text, setText] = useState<string>("test");
  const [src, setSrc] = useState<string>("");

  const generate = () => {
    QRCode.toDataURL(text).then(setSrc);
  };

  return (
    <div className="flex flex-col flex-1 items-center justify-center bg-zinc-50 font-sans dark:bg-black gap-4">
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
        className="border p-2 rounded"
        placeholder="Enter text for QR code"
      />
      <button onClick={generate} className="px-4 py-2 bg-black text-white rounded">
        Generate QR Code
      </button>
      {src && <img src={src} alt="qrcode" />}
    </div>
  );
}
```
