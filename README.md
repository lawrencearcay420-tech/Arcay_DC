1. Why do we await params in Next.js 16?
We use await params because params are asynchronous in Next.js 16, so we need to wait for them before accessing their values.

2. When does loading.tsx show, and when does error.tsx show?
loading.tsx appears while a page is loading, while error.tsx appears when something goes wrong or an error happens on the page.

3. Why must error.tsx start with "use client"?
Because error.tsx needs to use client-side features like React hooks and event handlers to handle and display errors.
"# Arcay_DC" 
