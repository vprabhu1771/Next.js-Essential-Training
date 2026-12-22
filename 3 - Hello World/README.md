# 1 - Project Setup

```bash
npx create-next-app@latest

What is your project named? hello-world
Would you like to use TypeScript? No / Yes
Would you like to use ESLint? No / Yes
Would you like to use Tailwind CSS? No / Yes
Would you like to use `src/` directory? No / Yes
Would you like to use App Router? (recommended) No / Yes
Would you like to customize the default import alias (@/*)? No / Yes
What import alias would you like configured? @/*

cd hello-world

npm run dev

http://localhost:3000
```

`app\page.tsx`

```tsx
import Image from "next/image";

export default function Home() {
  return (
    <div>
      Hello World
    </div>
  );
}
```

![Image](3.PNG)
![Image](4.PNG)