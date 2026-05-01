# install : npx create-next-app@latest

# notes Link : https://drive.google.com/file/d/1Ddpxt6odv3M7xwQfrQk6qzXBmMLigfjd/view

# Video Link 1: https://www.youtube.com/watch?v=Mct6dyl_gz4&t=6678s

<--------------------- What is Next.js? ------------------------>

Next.js is a React framework that helps you build fast, SEO-friendly, and full-stack web applications.
In simple words:
Next.js = React + Backend features + Performance optimization

It is created by the company Vercel.

Why do we use Next.js?
1. Server-Side Rendering (SSR)

Normally in React:
Page loads → JS runs → then content appears
In Next.js:
Content is generated on the server first
Page loads faster
Benefit: Better performance + better user experience

2. SEO Friendly (Very Important)
React apps are not SEO friendly by default.
Next.js:
Sends ready HTML to browser
Google can easily read it

Used for:
Blogs, e-commerce, company websites

3. Automatic Routing
In React:
You use React Router

In Next.js:
File name = Route
Example:
app/about/page.js  →  /about
app/contact/page.js → /contact

No extra setup needed.

4. Backend inside Next.js (API Routes)

You can create backend APIs inside the same project.

Example:

app/api/users/route.js

Now you have:
Frontend
Backend
in one project.

5. Faster Performance
Next.js gives:
Image optimization
Code splitting
Lazy loading
Server Components
Websites load much faster than normal React apps.

When should we use Next.js?
Use Next.js when you need:
SEO (Google ranking)
Fast loading website
Full-stack app in one project
Production-level applications

Examples:
E-commerce
Blog platform
Portfolio
SaaS apps

Simple Difference (Interview)
React	                             Next.js
Only frontend library	        Full-stack framework
Client-side rendering	        SSR + SSG + CSR
Manual routing              	Automatic routing
Not SEO friendly	            SEO friendly

One-line Interview Answer
“Next.js is a React framework that provides server-side rendering, automatic routing, API routes, and performance optimization to build fast and SEO-friendly full-stack applications.”


<-------------------------------------------------------------------------------------->
Video 1 : https://www.youtube.com/watch?v=Mct6dyl_gz4&t=3s
Video 2 : https://www.youtube.com/watch?v=kbl-jk5Z05s&t=28768s
