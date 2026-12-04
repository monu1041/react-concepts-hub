# React Server Components (RSC) Composition Demo

This project demonstrates a core pattern in modern React Server Component frameworks (like Next.js App Router): **how a Server Component can render and pass content into a Client Component**.

## The Problem
While Server Components can easily import and render Client Components, **Client Components cannot directly import Server Components** because server-side code (like database queries or secure backend logic) cannot execute in the browser bundle.

## The Solution: The Children Pattern
To solve this, a parent Server Component can render a Server Component first and pass it into a Client Component as children or props.

⚠️ Note on Vite vs. RSC Frameworks (Next.js):
If you are testing this in a standard Vite project, importing a Server Component inside a Client Component might not throw an error. This happens because Vite builds everything for the client side and doesn't enforce true React Server Component boundaries. In a true RSC framework (like Next.js App Router), direct imports from client to server either force the child into a client component or trigger build-time errors if server-only code is detected. Always use the children prop pattern to maintain strict separation!

---

## Folder Structure

```text
your-existing-project/
├── components/
│   ├── ClientWrapper.jsx    # Client Component ("use client") with local state
│   └── ServerChild.jsx      # Server Component rendered securely on the server
└── App.jsx         # Server Component page bringing them together
```

---

## Quick Code Overview

### 1. The Server Child (`components/ServerChild.jsx`)
```jsx
export default function ServerChild() {
  return (
    <div style={{ backgroundColor: "#f0f4f8", padding: "0.5rem" }}>
      <p>📦 I am a Server Component rendered safely on the server!</p>
    </div>
  );
}
```

### 2. The Client Wrapper (`components/ClientWrapper.jsx`)
```jsx
"use client";

import { useState } from "react";

export default function ClientWrapper({ children }) {
  const [count, setCount] = useState(0);

  return (
    <div style={{ border: "2px solid #0070f3", padding: "1rem", borderRadius: "8px" }}>
      <h3>⚡ I am a Client Component</h3>
      <button onClick={() => setCount(count + 1)}>
        Client State Count: {count}
      </button>
      
      <div style={{ marginTop: "1rem" }}>
        {children}
      </div>
    </div>
  );
}
```

### 3. The Demo Page (`App.jsx`)
```jsx
import ClientWrapper from "./components/ClientWrapper";
import ServerChild from "./components/ServerChild";

export default function RscDemoPage() {
  return (
    <div style={{ padding: "2rem" }}>
      <h1>Server-to-Client Composition Demo</h1>
      <p>This page demonstrates passing a Server Component into a Client Component.</p>
      
      <ClientWrapper>
        <ServerChild />
      </ClientWrapper>
    </div>
  );
}
```