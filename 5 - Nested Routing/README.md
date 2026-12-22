# 1 - Basic Routing Setup

Create Folder Under src -> app

for eg:

about

inside about folder create file called page.tsx

`page.tsx`

```tsx
export default function About() {
  return (
    <h1>about page</h1>
  );
}
```

```
http://localhost:3000/about/
```

let's create another folder inside about -> privacy_policy

inside privacy_policy folder create file called page.tsx

`page.tsx`

```tsx
export default function PrivacyPolicy() {
  return (
    <div>
      <h1>privacy policy</h1>
      <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit.</p>
    </div>
  );
}
```

```
http://localhost:3000/about/privacy_policy
```