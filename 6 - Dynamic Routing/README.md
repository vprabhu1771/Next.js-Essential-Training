# 1 - Basic Routing Setup

Create Folder Under src -> app

for eg:

products

inside products folder create file called page.tsx

`page.tsx`

```tsx
export default function Products(){
    return <h1>products page</h1>
}
```

```
http://localhost:3000/products
```

let's create another folder inside products -> [productsid]

inside `[productsid]` folder create file called page.tsx


`page.tsx`

```
export default function ProductsDetail(
    {params}:{params:{productsid:string}}
)
{
    return (
    <div>
        <h1>products Detail about {params.productsid}</h1>
    </div>
    );

}
```

```
http://localhost:3000/products/2
```