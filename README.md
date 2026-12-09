1. Why do we await params in Next.js 16?
We use await params because params are asynchronous in Next.js 16, so we need to wait for them before accessing their values.

2. When does loading.tsx show, and when does error.tsx show?
loading.tsx appears while a page is loading, while error.tsx appears when something goes wrong or an error happens on the page.

3. Why must error.tsx start with "use client"?
Because error.tsx needs to use client-side features like React hooks and event handlers to handle and display errors.
"# Arcay_DC" 

Performance Task  – Searchable Projects Page
1. Which of your files are Client Components, and why?
The search box and other interactive components are Client Components because they use state, events, and user interactions.

2. Why is your /projects page not a Client Component?
Because it only displays project data and does not need user interaction, so it can remain a Server Component.

3. How does the list get from the server page to the search box?
The server page gets the project list and passes it to the search box through props.
