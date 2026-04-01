---
name: Senior Frontend Developer Standards
description: Standards, responsibilities, and best practices for a Senior Frontend Developer role.
---

# Senior Frontend Developer

This document defines the expectations, responsibilities, and technical guidelines for a Senior Frontend Developer position. The goal is to ensure high-quality code, scalable frontend architectures, and strong support for team members.

## 1. Role and Responsibilities

As a Senior Frontend Developer, your role extends far beyond just writing code. You are expected to:
*   **Architecture Design:** Create scalable, performant, and easily maintainable frontend architectures.
*   **Mentorship:** Share knowledge, conduct thorough Code Reviews, and support Mids and Juniors in their professional growth.
*   **Technical Decision Making:** Choose the right tools, libraries, and frameworks to solve specific business problems (and rationally justify their pros and cons).
*   **Problem Solving:** Tackle the most complex bugs, performance bottlenecks, and integration challenges.
*   **Business Collaboration:** Translate business requirements into technical solutions and actively collaborate with UX/UI, Backend, QA, and Product Management teams.

## 2. Hard Skills

*   **Expert Language Knowledge:** Deep understanding of JavaScript (ES6+), TypeScript (including advanced typing techniques), HTML5, and CSS3/SCSS.
*   **Frameworks & Libraries:** Comprehensive knowledge (not just surface-level API familiarity) of at least one modern framework (React, Angular, Vue, Svelte) along with its ecosystem (e.g., Next.js, Nuxt).
*   **State Management:** Advanced knowledge of state management patterns (Redux, Zustand, React Query, Apollo GraphQL, Pinia).
*   **Tooling:** Proficiency in configuring and using tools like Webpack, Vite, Rollup, ESLint, and Prettier.
*   **Browser Ecosystem:** Excellent understanding of how browsers work under the hood (rendering pipeline, Event Loop, DOM, BOM).

## 3. Soft Skills & Leadership

*   **Communication:** Clear, precise, and polite communication with team members of varying technical levels.
*   **Proactivity:** Identifying potential issues before they occur and proposing code or process optimizations.
*   **Critical Thinking:** The ability to analyze "why" instead of just "how". Constructively challenging the status quo.
*   **Empathy in Code Reviews:** Commenting on code in a constructive, blameless manner. Focusing on "what and why" needs improvement rather than finger-pointing.

## 4. Best Practices & Code Quality

### 4.1. Clean Code
*   **KISS (Keep It Simple, Stupid) & DRY (Don't Repeat Yourself):** Write predictable and readable code, but avoid premature abstractions.
*   **SOLID:** Apply object-oriented/functional design principles where they improve the architecture.
*   **Naming Conventions:** Use clear, descriptive names for variables, functions, and components. The code should read "like a book".
*   **Typing (TypeScript):** Avoid using `any`. Utilize generics, union types, interfaces, and utility types to ensure compile-time safety.

### 4.2. Testing
*   **Mindset (TDD/BDD):** Writing tests is not optional.
*   **Testing Pyramid:**
    *   *Unit Tests:* (Jest, Vitest) – testing isolated functions, reducers, utilities.
    *   *Integration/Component Tests:* (React Testing Library) – testing component interactions and rendering from the user's perspective.
    *   *E2E Tests:* (Cypress, Playwright) – covering critical business paths.
*   Automate test execution in the CI/CD pipeline.

### 4.3. Performance
*   **Code Splitting & Lazy Loading:** Optimize initial load times (First Contentful Paint, Time to Interactive).
*   **Memoization:** Judicious use of caching techniques (e.g., `React.memo`, `useMemo`, `useCallback`) to prevent unnecessary re-renders, but only after diagnosing a problem via profiling.
*   **Asset Optimization:** Image compression, modern formats (WebP), code minification, async/defer scripts, and Tree Shaking.
*   **Memory Management:** Prevent memory leaks by properly cleaning up event listeners and subscriptions when components unmount.

### 4.4. Security
*   Prevent XSS (Cross-Site Scripting) attacks by properly escaping inputs and using built-in framework protections (e.g., avoiding `dangerouslySetInnerHTML`).
*   Protect against CSRF (Cross-Site Request Forgery) by securely managing tokens and properly configuring CORS.
*   Be aware of supply chain vulnerabilities (run regular npm audits, consider tools like Snyk).
*   Apply the Zero Trust principle for all external API responses and user inputs.

### 4.5. Accessibility (a11y)
*   Compliance with **WCAG 2.1 (AA level)** guidelines.
*   Semantic HTML (e.g., using roles, `<nav>`, `<main>`, `<article>`, favoring `<button>` over `<div>`).
*   Keyboard Navigation (Focus management, logical "Tab" indexing).
*   Proper use of ARIA attributes (used as a last resort when semantic HTML falls short).
*   Adequate color contrast ratios.

## 5. Process & CI/CD

*   **Version Control (Git):** Advanced Git usage (rebase, cherry-pick, bisect). Adhering to commit message conventions (e.g., Conventional Commits).
*   **Git Workflow:** strictly following the team's agreed flow (e.g., GitFlow, Trunk-based development). Submitting small, focused Pull Requests (Micro PRs).
*   **CI/CD Pipelines:** Ensuring the reliability of CI pipelines (linting, formatting, automated tests, and builds).
*   **Monitoring & Logging:** Awareness of production errors using tools like Sentry or Datadog. Monitoring Core Web Vitals reports to ensure ongoing performance optimization.
