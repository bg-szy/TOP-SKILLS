---
name: javascript-development
description: "JavaScript/TypeScript ES2024+, async/await, DOM manipulation, Node.js, and API integration. Use when writing vanilla JS/TS code, working with REST/fetch APIs, implementing frontend logic, or configuring JS build tools."
metadata:
  last_updated: "2026-12-13"
  tags: "[javascript, development, testing, quality, automation]"
  version: "2.1"
---
# JavaScript Development

> Optimized for ECMAScript 2024+, Node.js 22+, TypeScript 5.5+, and modern browser or server-first JavaScript runtimes.

Expert guidance for writing modern JavaScript code with ES2024+ features, async programming patterns, DOM manipulation, API integration, and best practices following official JavaScript resources at https://developer.mozilla.org/en-US/docs/Web/JavaScript.

- Leverage native parallel subagent dispatch and 200k+ context windows where available.

<!-- MCP:START -->

<!-- PORTABILITY:START -->
## Cross-Client Portability

Place the folder in a skill directory the client scans: `.github/skills` or
`.copilot/skills` (Copilot), `.claude/skills` (Claude Code), or `.agents/skills`
(Codex and other compatible clients). Codex user skills are commonly stored in
`.agents/skills` under the user home; `.codex/skills` remains a compatibility location.
If the active client does not discover skills, follow the workflow manually.

<!-- PORTABILITY:END -->

## MCP Availability And Fallback

Preferred MCP Server: None required

- Use the documented CLI, local files, or manual workflow when MCP is unavailable.
- Report the evidence checked; do not claim an MCP operation that did not run.

<!-- MCP:END -->

## Anti-Patterns

- Copying outdated browser or framework patterns: Deprecated APIs and old workarounds add complexity immediately.
- Skipping abort, timeout, or response checks in async code: Network paths fail at the edges first, not on the happy path.
- Treating accessibility as a final polish pass: Markup and state shape are harder to fix after the component contract is set.

## Verification Protocol

Before claiming "skill applied successfully":

1. Pass/fail: The Javascript Development implementation names the target runtime, framework version, and affected files.
2. Pass/fail: Build, lint, test, or equivalent local validation is run for the changed surface.
3. Pass/fail: Edge cases for errors, dependency drift, and environment differences are addressed or explicitly out of scope.
4. Pressure-test scenario: Apply the workflow to a change that passes happy-path tests but fails one boundary condition.
5. Success metric: Zero untested success claims; every implementation claim maps to a command or artifact.

## Before and After Example

```javascript
// Before
async function loadProfile() {
  const response = await fetch('/api/profile');
  return response.json();
}

// After
export async function loadProfile(signal) {
  const response = await fetch('/api/profile', { signal });
  if (!response.ok) {
    throw new Error(`Profile request failed: ${response.status}`);
  }
  return response.json();
}
```

Adds cancellation and explicit response validation so network failures do not masquerade as parsing bugs.

## Activation Conditions

Use symptom -> action triggers: when one matches, apply this skill and verify with the protocol below.

**Core JavaScript Development:**
- Writing modern JavaScript with ES2024+ features
- Creating React components and hooks
- Working with DOM manipulation and events
- Implementing forms and user interactions
- Managing state in frontend applications

**Asynchronous Programming:**
- Using Promises and async/await patterns
- Fetching data from APIs
- Handling loading and error states
- Implementing retry mechanisms
- Working with concurrent operations

**Data Handling:**
- Manipulating arrays and objects
- Using modern array methods (map, filter, reduce, find)
- Working with JSON data
- LocalStorage and session management
- Data transformation and formatting

**API Integration:**
- Fetch API for HTTP requests
- Axios for advanced HTTP client features
- RESTful API design and consumption
- Authentication with JWT tokens
- CORS and error handling

---

## Part 1: Modern JavaScript (ES2024+)

### New Features & Syntax

```javascript
// Logical Assignment Operators (ES2021)
const obj = { a: 1 };
obj.a ??= 10;  // Only assign if obj.a is null/undefined
console.log(obj.a); // 1 (no change)

obj.b ??= 20;  // Assign if missing
console.log(obj.b); // 20

// Numeric Separators (ES2021)
const billion = 1_000_000_000;
const bytes = 0xff_13_ff; // Hex

// String methods (ES2022)
const str = "Hello World";
console.log(str.replaceAll('l', 'L')); // "HeLLo WorLd"
console.log(str.at(-1)); // "d" (last character)

// Array methods (ES2023)
const array = [1, 2, 3, 4, 5];
console.log(array.toReversed()); // [5, 4, 3, 2, 1]
console.log(array.toSorted()); // [1, 2, 3, 4, 5]
console.log(array.with(2, 99)); // [1, 2, 99, 4, 5] (non-mutating)

// Hashbang (for scripts)
#!/usr/bin/env node
console.log("Executable script!");

// Object.groupBy (ES2024)
const people = [
    { name: "Alice", age: 25, role: "admin" },
    { name: "Bob", age: 30, role: "user" },
    { name: "Charlie", age: 25, role: "user" },
];

const groupedByAge = Object.groupBy(people, ({ age }) => age);
console.log(groupedByAge);
// { 25: [{name: "Alice", age: 25, role: "admin"}, ...], 30: [...] }

const groupedByRole = Map.groupBy(people, ({ role }) => role);
console.log(groupedByRole);
// Map { "admin" => [...], "user" => [...] }
```

### Template Literals & Tagged Templates

```javascript
// Template literals with expressions
const firstName = "John";
const lastName = "Doe";
const greeting = `Hello, ${firstName} ${lastName}!`;

// Tagged template for custom formatting
function highlight(strings, ...values) {
    return strings.reduce((result, str, i) => {
        return result + str + (values[i] ? `<strong>${values[i]}</strong>` : '');
    }, '');
}

const message = highlight`User ${firstName} is online.`;
// "User <strong>John</strong> is online."
```

### Destructuring & Spread

```javascript
// Object destructuring
const user = { id: 1, name: "Alice", email: "alice@example.com", role: "admin" };
const { name, email, role: userRole } = user;
console.log(name, email, userRole); // "Alice", "alice@example.com", "admin"

// Array destructuring
const numbers = [1, 2, 3, 4, 5];
const [first, second, ...rest] = numbers;
console.log(first, second, rest); // 1, 2, [3, 4, 5]

// Destructuring in function parameters
function processRecipe({ title, difficulty, ingredients = [] }) {
    return `${title} (${difficulty}) - ${ingredients.length} ingredients`;
}

const recipe = { title: "Pasta", difficulty: "Medium", ingredients: ["Pasta", "Sauce"] };
processRecipe(recipe); // "Pasta (Medium) - 2 ingredients"
```

---

## Part 2: Async Programming

See [async and API integration examples](./references/async-and-api-integration.md) for code patterns and failure handling.
## Part 3: API Integration

See the [async and API integration reference](./references/async-and-api-integration.md) for request and error-handling examples.
## Parts 4-6: Browser, Data, and Date Patterns

See [browser and data patterns](./references/browser-and-data-patterns.md) for the detailed examples.
## Parts 7-8: State and Utility Patterns

See [state and utility patterns](./references/state-and-utility-patterns.md) for implementation examples.
## Part 8: Utility Functions

See the [state and utility reference](./references/state-and-utility-patterns.md) for reusable examples.
## JavaScript Development Best Practices

### Code Quality
- [ ] Use `const` and `let` instead of `var`
- [ ] Use strict mode (`'use strict'`)
- [ ] Add JSDoc comments for functions
- [ ] Use modern ES2024+ features
- [ ] Avoid global variables
- [ ] Use meaningful variable and function names

### Asynchronous Code
- [ ] Prefer async/await over .then() chains
- [ ] Handle errors with try-catch
- [ ] Use Promise.all for parallel operations
- [ ] Implement retry logic for network requests
- [ ] Provide loading states for async operations

### DOM & Events
- [ ] Use event delegation for dynamic content
- [ ] Clean up event listeners to prevent memory leaks
- [ ] Use dataset for custom data attributes
- [ ] Validate form input before submission
- [ ] Use debouncing/throttling for rapid events

### Performance
- [ ] Minimize DOM manipulation
- [ ] Use document fragments for bulk inserts
- [ ] Implement lazy loading for images/lists
- [ ] Cache expensive computations
- [ ] Use requestAnimationFrame for animations

### Security
- [ ] Sanitize user input to prevent XSS
- [ ] Use HTTPS for API calls
- [ ] Store tokens securely (HttpOnly cookies)
- [ ] Validate data from localStorage
- [ ] Implement CSRF protection

---

## Modern Component and Testing Examples

### Server Components
```jsx
export default async function ProfileCard({ userId }) {
  const user = await getUser(userId);
  return <section>{user.name}</section>;
}
```

### Error Boundaries
```jsx
import { ErrorBoundary } from 'react-error-boundary';

<ErrorBoundary fallbackRender={() => <p>Something went wrong.</p>}>
  <ProfileDashboard />
</ErrorBoundary>
```

### Accessibility Testing Tools
```jsx
import { axe } from 'jest-axe';

test('search form has no obvious accessibility violations', async () => {
  const { container } = render(<SearchForm />);
  expect(await axe(container)).toHaveNoViolations();
});
```

## Common Pitfalls

- Copying outdated browser or framework patterns: Deprecated APIs and unnecessary workarounds add complexity immediately.
- Skipping response and abort handling: Network code fails in edge cases first, so the happy path alone is misleading.
- Treating accessibility as post-processing: Component structure is harder to fix later if semantics were not built in from the start.

## References & Resources

### Official Documentation
- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript) — Complete JavaScript reference
- [ECMAScript 2024 Spec](https://tc39.es/ecma262/) — Latest language specification
- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) — HTTP requests with Fetch
- [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Storage) — LocalStorage and SessionStorage

### Libraries & Tools
- [Axios Documentation](https://axios-http.com/) — Popular HTTP client library
- [Vite Documentation](https://vitejs.dev/) — Build tool for modern web apps
- [ESLint](https://eslint.org/) — Code linting for JavaScript
- [Prettier](https://prettier.io/) — Code formatting tool

### Learning Resources
- [JavaScript.info](https://javascript.info/) — Modern JavaScript tutorial
- [JavaScript 30](https://javascript30.com/) — 30-day JavaScript challenge
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS) — Deep dive into JavaScript


---

## Related Skills

- [react-development](../react-development/SKILL.md): Use it when the workflow also needs React component architecture and client or server boundaries.
- [nextjs-development](../nextjs-development/SKILL.md): Use it when the workflow also needs Next.js App Router and server-first React patterns.
- [vite-development](../vite-development/SKILL.md): Use it when the workflow also needs Vite build and development-server configuration.
- [web-testing](../web-testing/SKILL.md): Use it when the workflow also needs browser and end-to-end testing evidence.
