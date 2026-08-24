# 前端与 Payment 业务英文面试问答

每个条目保留原始中文主题，并提供英文面试问题和英文示例回答。答案使用简单英语，个人经历类答案可根据实际面试场景调整。

## 一、浏览器 & HTML/CSS 基础

### HTML 标签自定义属性

Question: How do you add and read custom data on an HTML element?

Answer: I use `data-*` attributes. They are valid HTML and keep page-specific application data separate from standard attributes. JavaScript can read them through `element.dataset`. The names change to camel case, and all values are strings.

```html
<button data-user-id="42">Pay</button>

<script>
  const button = document.querySelector("button");
  console.log(button.dataset.userId); // "42"
</script>
```

I do not put secrets in these attributes because users can see and change them. I also do not use ARIA attributes for application data. ARIA is for accessibility.

### HTML5 新特性

Question: What useful features did HTML5 add?

Answer: HTML5 added semantic tags such as `header`, `nav`, `main`, `article`, and `footer`. These tags make the page structure easier to understand. It also added native audio and video, canvas, better form input types, and form validation attributes. Modern browser APIs such as local storage, web workers, geolocation, and the History API are also often discussed with HTML5.

### script 标签 defer 和 async 的区别

Question: What is the difference between `defer` and `async` on a script tag?

Answer: Both attributes let an external classic script download while HTML parsing continues. An `async` script runs as soon as it is ready, so it may pause parsing. Async scripts do not keep document order. They are useful for independent code such as analytics.

A `defer` script waits until HTML parsing is complete. Deferred scripts keep document order and run before `DOMContentLoaded`. They are useful when code needs the DOM or another script. A module script is deferred by default. The `defer` attribute has no effect on a module script, but `async` does.

### 检测元素是否在可视窗口内

Question: How can you check whether an element is inside the browser viewport?

Answer: For one check, I use `getBoundingClientRect()`. This example returns `true` when any part of the element overlaps the viewport.

```js
function isInViewport(element) {
  const rect = element.getBoundingClientRect();

  return (
    rect.bottom > 0 &&
    rect.right > 0 &&
    rect.top < window.innerHeight &&
    rect.left < window.innerWidth
  );
}
```

For continuous checks, lazy loading, or view tracking, I prefer `IntersectionObserver`. The browser reports when the element crosses a visibility threshold, so I do not need a heavy scroll handler.

```js
const observer = new IntersectionObserver(([entry]) => {
  console.log(entry.isIntersecting);
}, { threshold: 0.1 });

observer.observe(document.querySelector(".target"));
```

### 行内元素与块级元素区别

Question: What is the difference between inline and block elements?

Answer: A block element normally starts on a new line and takes the available width. Width, height, and all margins can change its box. Examples are `div`, `p`, and `section`.

An inline element stays in the current text line and normally uses only the space its content needs. Width and height do not normally apply to a non-replaced inline element. Examples are `span`, `a`, and `strong`. CSS can change the default behavior with `display`. I use `inline-block` when an element should stay inline but still accept width and height.

### CSS 水平垂直居中实现方案

Question: How do you center an element both horizontally and vertically with CSS?

Answer: Flexbox is a common choice. The parent controls both axes.

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

CSS Grid is shorter when the parent only needs simple centering.

```css
.parent {
  display: grid;
  place-items: center;
}
```

For an absolutely positioned element, I can use `top: 50%`, `left: 50%`, and `transform: translate(-50%, -50%)`. For horizontal centering of a block with a known or limited width, `margin-inline: auto` is often enough.

### flex 布局相关

Question: How does Flexbox work, and which properties do you use most often?

Answer: Flexbox lays out items on a main axis and a cross axis. `flex-direction` selects the main axis. `justify-content` places items on that axis. `align-items` places them on the cross axis. I use `flex-wrap` when items may move to another line, and `gap` for spacing.

On a flex item, `flex-grow` controls extra space, `flex-shrink` controls shrinking, and `flex-basis` sets the starting size. The `flex` shorthand sets all three. `align-self` changes one item's cross-axis position. If a flex child with long content refuses to shrink, `min-width: 0` is often the fix.

### 伪类与伪元素区别

Question: What is the difference between a CSS pseudo-class and a pseudo-element?

Answer: A pseudo-class selects an existing element in a state or relationship. Examples are `:hover`, `:focus-visible`, `:checked`, and `:nth-child()`.

A pseudo-element selects a part of an element or creates a generated box. Examples are `::before`, `::after`, `::first-line`, and `::selection`. Pseudo-elements normally use two colons. I do not put important accessible content only in `::before` or `::after` because assistive tools may not handle it in the same way.

## 二、JavaScript 基础

### Object 和 Map 的区别

Question: What is the difference between an `Object` and a `Map` in JavaScript?

Answer: An object is a good choice for a record with known fields. Its keys are strings or symbols, and it works directly with JSON. It also inherits from a prototype unless I create it with `Object.create(null)`.

A `Map` is useful for a collection whose keys change at runtime. A key can be any value, including an object. A map keeps insertion order, has a `size` property, is directly iterable, and has clear methods such as `get`, `set`, `has`, `delete`, and `clear`. Performance depends on the use case, so I do not claim that `Map` is always faster.

### Promise 全部方法；新旧 token 刷新，旧 token 过期后端如何处理认证凭证

Question 1: What are the Promise methods, and what does each one do?

Answer 1: A promise has three states: pending, fulfilled, and rejected. Its instance methods are:

- `then()` handles a fulfilled result and can also handle a rejection.
- `catch()` handles a rejection.
- `finally()` runs cleanup code after settlement. It normally keeps the original value or error.

The static methods are:

- `Promise.resolve()` returns a promise resolved with a value. It adopts the state of an input promise or thenable.
- `Promise.reject()` creates a rejected promise.
- `Promise.all()` waits for every input and rejects when the first input rejects.
- `Promise.allSettled()` waits for every input and reports each result.
- `Promise.race()` settles with the first input that settles.
- `Promise.any()` fulfills with the first fulfilled input. It rejects with `AggregateError` if all inputs reject.
- `Promise.try()` calls a function and turns its return value or thrown error into a promise.
- `Promise.withResolvers()` returns a new promise together with its `resolve` and `reject` functions.

I check runtime support before using newer methods such as `Promise.try()`.

Question 2: How should access token refresh work, and how should the backend handle an old or expired token?

Answer 2: I use a short-lived access token and a longer-lived refresh token. The backend checks the access token on every protected request. If it is expired, the backend returns `401 Unauthorized` with a clear error code. It does not accept the old credential.

The client sends the refresh token only to the refresh endpoint. The backend checks that the token is valid, has not expired, belongs to the right client and session, and has not been revoked. It then issues a new access token. For stronger security, it also rotates the refresh token and invalidates the old refresh token. If an old refresh token is used again, the backend can revoke the whole token family and require login.

For an opaque refresh token, the server can store only its hash or a session identifier. In a browser, an `HttpOnly`, `Secure`, and suitable `SameSite` cookie is a common place for the refresh token. A cookie-based refresh endpoint also needs CSRF protection. If immediate access token revocation is required, the backend can check a session ID or token version in a server-side store. Otherwise, an old access token normally stays valid until its short expiry time.

The client should send only one refresh request when several API calls fail at the same time. Other failed calls can wait for that result. If refresh fails, the client clears its session and sends the user to login.

### 浏览器工作原理，HTML 解析、script 执行流程、V8 引擎机制

Question: What happens from loading an HTML page to running JavaScript and drawing the page?

Answer: In Chrome, the browser fetches the HTML and gives it to a renderer process. Blink parses the HTML into the DOM. It parses CSS into the CSSOM. A normal classic script can pause the HTML parser while the script downloads and runs. Deferred, async, and module scripts follow their own timing rules.

The browser combines the DOM and CSSOM into a render tree. It calculates layout, paints pixels, and composites layers on the screen. A DOM or style change may cause more layout, paint, or compositing work.

JavaScript runs on the main thread unless code uses a worker. The event loop takes tasks from queues. After the current call stack is empty, it runs queued microtasks such as Promise callbacks before moving to the next task. The browser can render between task turns.

V8 is Chrome's JavaScript engine. It does not parse HTML. V8 parses JavaScript into an abstract syntax tree and Ignition produces bytecode. Sparkplug, Maglev, and TurboFan can compile active code into faster machine code. V8 uses type feedback, hidden classes, and inline caches to optimize property access. If an assumption becomes false, it can deoptimize the code. Its garbage collector frees objects that are no longer reachable.

### 设计模式有哪些

Question: Which JavaScript design patterns do you know, and when would you use them?

Answer: Common creational patterns include Factory, Singleton, and Builder. Structural patterns include Adapter, Facade, Decorator, and Proxy. Behavioral patterns include Observer, Strategy, Command, and State.

In frontend code, I often see the Module pattern for private scope, Factory when object creation can vary, Observer or publish-subscribe for events, Strategy for replaceable business rules, and Adapter for different API shapes. React also favors component composition. I use a pattern only when it makes the code easier to change or test.

### JSX 和 HTML 的区别

Question: What is the difference between JSX and HTML?

Answer: HTML is markup that a browser parses into DOM nodes. JSX is a JavaScript syntax extension. A build tool changes it into JavaScript calls that describe React elements.

JSX can use JavaScript expressions inside `{}`. Most property names use camel case, such as `onClick` and `tabIndex`. It uses `className` instead of `class` and `htmlFor` instead of `for`. Tags must close, and a component must return one parent element or a fragment. Custom component names start with a capital letter. Event props receive functions, not JavaScript strings. React escapes text values by default, which reduces accidental HTML injection.

## 三、React & TypeScript 框架核心

### React Hooks 使用

Question: Which React Hooks do you often use, and how do you use them correctly?

Answer: I use `useState` for local state and `useEffect` to connect a component to an external system, such as an API, timer, or browser event. An effect should have the correct dependencies and should clean up subscriptions or timers. I use `useRef` for DOM access or a value that should not cause a render. I use `useMemo` and `useCallback` only when they solve a real performance problem. If several components need the same stateful logic, I move that logic into a custom Hook.

### Fiber 架构原理

Question: What is React Fiber, and why does React need it?

Answer: Fiber is React's internal data structure and rendering system. React represents each component as a Fiber node and splits rendering work into small units. It can pause, continue, or discard render work based on priority. This helps React keep the page responsive when an update is large. The render phase can be interrupted, so it must stay free of side effects. The commit phase applies the final DOM changes and runs as one continuous step.

### React.Memo

Question: What does `React.memo` do, and when would you use it?

Answer: `React.memo` wraps a function component. When the parent renders again, React compares the old and new props. If the props are equal, React can skip rendering that child. The default comparison is shallow. It does not stop renders caused by the component's own state or context. It also gives little value if the parent creates new object or function props on every render. I use it after checking the component with React DevTools Profiler.

### 避免组件不必要渲染的方式

Question: How do you reduce unnecessary renders in a React application?

Answer: I keep state close to the component that uses it and split large components into smaller parts. I use `React.memo` for children that render often with the same props. When needed, `useMemo` and `useCallback` keep expensive values or callback references stable. I avoid putting fast-changing data into a large Context, and I use focused selectors in a state store. I also update state without mutation and use stable list keys. Before adding an optimization, I use the Profiler to find the real cost.

### TS 场景题：对象原有 3 个属性，删除 2 个属性，TS 类型如何设计

Question: An object has three properties, but you need a result with only one property. How would you design the TypeScript types?

Answer: I usually create a new object instead of deleting fields from the original object. `Omit` clearly describes the result type, and object rest syntax keeps the runtime value consistent with that type.

```ts
type User = {
  id: string;
  name: string;
  email: string;
};

type UserId = Omit<User, "name" | "email">;

const user: User = { id: "1", name: "Ray", email: "ray@example.com" };
const { name, email, ...userId } = user;
// userId is { id: string }
```

If I must use the `delete` operator, the fields must be optional in the source type. However, returning a new object is often safer because it does not change shared data.

### 微前端：没有实际接触，谈个人理解与落地实施思路

Question: You have not used micro-frontends in production. What is your understanding, and how would you introduce them?

Answer: I have not used micro-frontends in a production project. My understanding is that a large frontend is divided by business area, and each team can build and release its part with a clear contract. A shell application can provide routing, login state, permissions, navigation, and a shared design system. A team may load each part through Module Federation, import maps, or an iframe when stronger isolation is needed.

I would first check whether separate release cycles and team ownership justify the extra complexity. Then I would build a small proof of concept for one low-risk module. I would define contracts for routes, events, shared dependencies, errors, and version support. I would also test CSS isolation, duplicate libraries, loading failures, monitoring, and rollback before moving more modules.

## 四、安全专题（Payment 业务重点高频）

### HTTP、XSS 攻击，Secure Token 相关；各类 Web 攻击方式

Question: What common web attacks should a payment application handle, and how would you reduce the risks?

Answer: Plain HTTP does not protect data in transit, so a payment application must use HTTPS and should enable HSTS. XSS runs untrusted script in the page. I reduce this risk by escaping output, sanitizing trusted rich text, avoiding unsafe DOM APIs, and using a strict Content Security Policy. A session token is safer in a cookie with `HttpOnly`, `Secure`, and a suitable `SameSite` setting. The server must still validate the token on every protected request.

Other risks include CSRF, SQL or command injection, broken access control, clickjacking, unsafe file uploads, and dependency attacks. Useful controls include CSRF tokens, parameterized database queries, server-side permission checks, frame restrictions, file type and size checks, dependency scanning, rate limits, and security logs. CORS is only a browser access rule. It is not authentication.

For a payment request, the server must check the amount, currency, order, and user instead of trusting browser values. An idempotency key helps stop a retry from creating a second charge. The server must verify the signature and event details of every payment webhook. Logs must never contain a full payment card number, also called a PAN, or a CVV.

### 认证体系、Token 相关常识

Question: How would you design authentication and token handling for a web application?

Answer: Authentication proves who the user is. Authorization decides what the user can do. I prefer a short-lived access token and a longer-lived refresh token. The refresh token should be protected, rotated after use, and revocable on logout or account risk. If several requests receive `401` at the same time, the client should run one refresh request and let the other requests wait for it.

A JWT is signed, but its payload is not secret. I do not put passwords or payment data in it. The server checks the signature, issuer, audience, expiry, token status, and user permissions. A `401` response means the user is not authenticated. A `403` response means the user is authenticated but does not have permission. The server, not the frontend, owns the final decision.

### 密码如何加密

Question: How should a system store user passwords safely?

Answer: Passwords should be hashed, not encrypted. Encryption can be reversed, but a password hash is designed for verification. For a new system, I prefer Argon2id with a unique random salt for every password. An older system may use bcrypt, and some regulated systems use PBKDF2. The cost settings should fit the current server and should be reviewed over time. An optional pepper should be stored in a secret manager, not in the database.

The login page must use HTTPS. The system should never log a password or return it to the client. Rate limits, failed-login controls, MFA, secure password reset, and checks against common or leaked passwords add more protection.

### 移动端适配安全考量

Question: What security points do you consider when adapting a payment service for mobile devices?

Answer: A smaller layout must not remove a security check. Hiding a button on mobile is not permission control, so the server must check every sensitive action. For a native app, I store credentials in Keychain or Keystore instead of normal local storage. For mobile web, I use secure cookie settings and avoid keeping sensitive data in JavaScript-readable storage.

I also validate deep links, use HTTPS, keep sensitive values out of logs and screenshots, and clear private cached data after logout. A WebView should only load approved content and should expose as little native access as possible. Payment actions need clear amount and payee details, protection from repeated submission, and server-side confirmation of the final result.

### 项目中做过哪些 security 安全实现

Question: What security work have you done in your projects?

Answer: In a recent Mini Program and admin project, I helped connect the login and permission flow. The frontend request layer checked whether the JWT was missing or clearly expired. It cleared local login state and sent the user back to the login page when needed. The UI used RBAC data from the server to control routes and actions, but the server still performed the final authentication and permission checks.

I also joined the work for Redis-based token refresh, logout, and failed-login limits. For coupon payment flows, the service checked the order and payment result before issuing a coupon. The UI blocked repeated clicks and showed clear loading, payment, and error states. These client checks improved the flow, but I treated server validation as the security boundary.

### 旧代码重构、安全迁移方案

Question: How would you refactor and migrate an old payment system without creating new security risks?

Answer: I would first map the old login flow, permissions, payment states, data writes, external callbacks, secrets, and known failure cases. I would add tests and logs around the current behavior before changing it. Then I would replace one small business path at a time behind a feature flag. The old and new code should use one clear authentication and permission contract.

For APIs and databases, I would make backward-compatible changes first. A database change should follow an expand, migrate, verify, and contract process. I would not let the old and new systems both create the same payment write. Idempotency keys, transaction rules, callback signature checks, audit logs, and reconciliation jobs help protect payment data. Each release needs monitoring, a tested rollback plan, and a record of who approved the migration. Secrets and real customer data must not be copied into test environments.

## 五、运维 & Docker

### Docker 相关运维知识

Question: What Docker and operations knowledge do you use in development and troubleshooting?

Answer: I have used Docker to keep development and test environments consistent and to reproduce project problems. An image is a read-only package, while a container is a running instance of that image. A Dockerfile builds the image, and Docker Compose can run related services such as the application, MySQL, and Redis.

For a reliable image, I use a small pinned base image, a multi-stage build, a non-root user, and a clear health check. I do not put secrets in the image. Persistent data belongs in a volume and needs a backup plan. During troubleshooting, I check container status, logs, health, network connections, mounted files, environment configuration, CPU, and memory. In production, I also need monitoring, graceful shutdown, restart rules, image scanning, and a rollback to a known image tag.

## 六、算法 / Coding（现场做题）

### 查询结果过滤并展示（JS 编码题）

Question: Given a list of users and a search input, how would you filter by name or email and show the results?

Answer:

I would trim the input and convert it to lower case. I would use `filter()` to check each user. An empty query should show all users. I would use `textContent` when I render the result, so user data is not treated as HTML.

```js
const users = [
  { id: 1, name: "Alice Chen", email: "alice@example.com" },
  { id: 2, name: "Ben Li", email: "ben@example.com" },
  { id: 3, name: "Cathy Wang", email: "cathy@example.com" },
];

const input = document.querySelector("#search");
const resultList = document.querySelector("#results");

function filterUsers(items, rawQuery) {
  const query = rawQuery.trim().toLowerCase();

  if (!query) {
    return items;
  }

  return items.filter((user) => {
    const name = user.name.toLowerCase();
    const email = user.email.toLowerCase();
    return name.includes(query) || email.includes(query);
  });
}

function renderUsers(items) {
  resultList.replaceChildren();

  if (items.length === 0) {
    const message = document.createElement("li");
    message.textContent = "No results found.";
    resultList.append(message);
    return;
  }

  const fragment = document.createDocumentFragment();

  for (const user of items) {
    const item = document.createElement("li");
    item.textContent = `${user.name} (${user.email})`;
    fragment.append(item);
  }

  resultList.append(fragment);
}

input.addEventListener("input", (event) => {
  const filteredUsers = filterUsers(users, event.target.value);
  renderUsers(filteredUsers);
});

renderUsers(users);
```

The filter costs O(n) time for each search. For a very large list, I could add a short debounce or move the search to the server.

### React 现场编码：15 分钟完成一个 React App，4‑5 个功能点，口述实现思路，不需要完整写代码

Question: How would you design and explain a small React app with four or five features in 15 minutes?

Answer:

I would build a small task app. It would let a user add a task, mark it as done, delete it, filter the list, and see the number of open tasks.

I would keep the task array and the current filter in the top component. Each task would have an `id`, `text`, and `done` value. I would split the UI into `TaskForm`, `TaskList`, `TaskItem`, and `TaskFilter` only if time allows. For a small exercise, one component is also acceptable.

I would implement the happy path first:

1. Use a controlled input and reject empty text.
2. Add a task with a stable ID.
3. Update one task with `map()`.
4. Delete one task with `filter()`.
5. Derive the visible list and open count during render.

I would use a `<form>` so Enter can submit. Buttons would have clear labels. I would not store derived data in state. If I had more time, I would add local storage, tests, and better error messages.

## 七、测试相关

### UT 单元测试、FT 功能测试、E2E 测试

Question: What are the differences between unit tests, functional tests, and end to end tests?

Answer:

A unit test checks one small piece of code, such as a function or component. It is fast and usually replaces outside dependencies with mocks.

A functional test checks one business function against its requirements. It may cover several modules. For example, it can check login validation or a payment form flow.

An end to end test checks a full user journey through the real application. It may include the browser, API, database, and other services. It gives more confidence, but it is slower and can fail for more reasons.

I use many unit tests, fewer functional tests, and a small set of end to end tests for critical paths. The exact mix depends on the risk of the product.

### Cypress 使用

Question: How do you use Cypress to write stable tests for a web application?

Answer:

My direct project testing experience is with Jest, Mocha, JUnit, and manual functional testing. I understand how Cypress works, but I would not claim production Cypress experience.

I would use Cypress to test browser behavior and important user flows. I would use stable selectors such as `data-cy`. I would use `cy.intercept()` to observe or stub network calls. I would wait for a named request instead of using a fixed delay.

For example:

```js
describe("user search", () => {
  it("shows users returned by the API", () => {
    cy.intercept("GET", "/api/users*", {
      fixture: "users.json",
    }).as("getUsers");

    cy.visit("/users");
    cy.get('[data-cy="search-input"]').type("Alice");
    cy.wait("@getUsers");
    cy.get('[data-cy="user-row"]').should("have.length", 1);
    cy.contains("Alice Chen").should("be.visible");
  });
});
```

Each test should control its own data and should not depend on another test. In CI, I would keep useful failure details. I would use full end to end tests for a small set of important journeys, such as login and payment.

## 八、项目管理 & Scrum / 软技能（大量情景题）

### Scrum & 任务管理

Question: How do you manage work in a Scrum team?

Answer:

I start with the Sprint Goal and clear acceptance criteria. The team breaks stories into small tasks and estimates the work together. I update the board every day and raise blockers early. If priorities change, I discuss the impact with the Product Owner and the team. A task is complete only when it meets the team's Definition of Done.

### Planning 阶段给定 3 个任务，中途新增任务、做不完该如何处理

Question: Three tasks were planned, but a new task arrives during the Sprint and the team cannot finish everything. What would you do?

Answer:

I would first ask why the new task is urgent and how it supports the Sprint Goal. I would review its size and impact with the team and the Product Owner. If it must enter the Sprint, we can remove or reduce work of similar size. If it is not urgent, it goes into the backlog for later planning.

I would report the risk early. We can split an unfinished story if one part still gives value. Work that does not meet the Definition of Done is not counted as complete. The team can plan the remaining work again in the next Sprint.

### 担任 Scrum Master 遇到棘手问题，timeline 要延期如何处理

Question: As a Scrum Master, how would you handle a difficult blocker that may delay the timeline?

Answer:

I would collect the facts first: the cause, the affected work, the owner, and the expected delay. I would help remove the blocker and bring in the right people. Then I would show the Product Owner and stakeholders the options. We may reduce scope, change the order of work, add help, or move the date.

I would not hide the risk or promise a date alone. I would record the decision, track the action items, and share short updates. After the issue is resolved, the team would discuss how to prevent the same problem.

### 一个完整 Sprint 包含哪些例会

Question: What meetings are included in a complete Sprint?

Answer:

A Sprint starts with Sprint Planning. The team has a Daily Scrum on each working day. Near the end, the team holds a Sprint Review with stakeholders and then a Sprint Retrospective. Backlog refinement also happens during the Sprint, although Scrum does not define it as a formal event.

Each meeting has a purpose. Planning sets the goal and plan. The Daily Scrum checks progress toward the goal. The Review checks the product result. The Retrospective improves how the team works.

### 项目有人要延期，怎么处理

Question: What would you do if a team member says that their task will be late?

Answer:

I would speak with the person and understand the reason, the remaining work, and any blocker. Then I would check which other tasks depend on it. The team may pair on the work, move part of it to another person, reduce scope, or change the delivery order.

I would tell affected people early and give a new forecast with the current facts. I would focus on the work, not blame the person. If the issue puts the project goal at risk, I would raise it to the project owner and agree on a decision.

### 项目全流程

Question: Can you describe the full delivery process of a software project?

Answer:

First, I clarify the problem, users, scope, success measures, and constraints. The team reviews the requirements, estimates the work, and identifies risks. We then design the user flow, technical solution, API, data, security, and test plan.

During development, we use small changes, code review, automated tests, and regular demos. The feature moves to a test environment for integration testing and user acceptance. Before release, we confirm monitoring, data migration, support, and a rollback plan. After release, we watch errors and business measures, fix issues, and review what we learned.

### Login 登录功能：从开发到交付需要关注哪些点

Question: What should you consider when delivering a login feature from development to production?

Answer:

I would first confirm the login methods, session rules, error messages, lockout rules, and recovery flow. The front end needs clear loading, error, and expired session states. It also needs keyboard access and usable form labels.

The app must use HTTPS. Passwords must never appear in logs. I prefer a cookie with `HttpOnly`, `Secure`, and a suitable `SameSite` value for a browser session when the system design supports it. The server should validate input, limit repeated attempts, protect against common attacks, and return safe error messages.

I would test success, wrong credentials, locked users, expired sessions, network errors, logout, and access to protected pages. Before release, I would check monitoring without recording passwords or tokens. I would also prepare a rollback plan and support notes.

### 完整项目从方案设计到落地实现，包含哪些环节

Question: How do you take a project from solution design to implementation?

Answer:

I start by confirming the problem and the result we want to measure. I compare possible solutions and write down the main tradeoffs. The design covers UI flow, API contracts, data changes, security, performance, test work, and release risks. I use a small proof of concept if one part is uncertain.

Next, I split the solution into small deliverable tasks and agree on owners and dependencies. The team implements it with code review and automated checks. We test it in a staging environment and ask users or business owners to accept it. We release in controlled steps, watch the result, and keep a rollback path.

### 团队代码风格不一致如何解决

Question: How would you solve inconsistent code style in a team?

Answer:

I would ask the team to agree on a small set of rules. Then I would put those rules into tools such as Prettier, ESLint, and EditorConfig. CI should check them on every change. This removes many style comments from code review.

For an old codebase, I would avoid one large formatting change unless the team plans it carefully. We can apply the rules to changed files first. The team should also document rules that tools cannot check and review them after a trial period.

### 项目里技术短板、不足，如何主动解决、引入新技术

Question: How do you address a technical gap and introduce a new technology safely?

Answer:

In a recent project, I needed to support login integration with a Java backend. My main background was frontend work, so Java 17, Spring Boot 3, Spring Security 6, and JWT were newer areas for me.

I started with the existing login call chain and the official documentation. I traced how the backend created, checked, refreshed, and cleared the JWT. I built and tested one small login path before changing more code. I also asked backend teammates to review security-sensitive changes.

This let me learn the stack while keeping the change small and easy to review. When I introduce new technology, I first prove that it solves the real problem. I start in a low risk area and add tests, notes, monitoring, and a rollback plan.

### 上一个项目扮演角色、遇到的挑战

Question: What was your role in your last project, and what challenge did you face?

Answer:

In my last project, I owned frontend delivery for a WeChat Mini Program and a React admin portal. Together, they had more than 100 pages and modules and served more than 10,000 members. We released every week. My work included reusable TypeScript components, login and permission flows, and performance fixes.

A main challenge was keeping behavior consistent across many pages while releases moved quickly. I moved repeated UI and request logic into shared TypeScript components and utilities. I also made login, permission, loading, payment, and error states clear. I reviewed the affected call chains and tested the main flows before each release. This made new work safer while the team kept its weekly release schedule.

### 如何持续关注前端技术、自我学习

Question: How do you keep learning and stay current with front end technology?

Answer:

I read official release notes for the tools I use. I also follow a few trusted engineering blogs and conference talks. I do not try every new library. I first ask whether it solves a real problem.

When a topic matters, I build a small example and write down what I learned. I share useful findings with my team through a short demo or document. Project feedback, production issues, and code reviews also guide what I study next.

### 自己主动做过哪些性能 / 业务优化

Question: What performance or business improvement have you started by yourself?

Answer:

I saw that the Mini Program startup package and repeated requests were hurting the user experience. I moved suitable pages and modules into subpackages, so the app loaded them only when needed. I also reused request results and removed repeated calls for the same data.

On payment pages, I made the loading, payment, success, and error states stable. I blocked repeated actions while a request was running and made retry paths clear. I checked network requests, startup behavior, and the main user flows before and after the changes. I do not have an exact percentage, so I explain the code and network changes that I verified.

### AI 辅助编程的实际感受

Question: What is your practical experience with AI assisted coding?

Answer:

I use Codex and Claude Code for code reading, small changes, tests, and review. I give the tool a focused task and enough project context. This includes the relevant files, expected behavior, and limits.

I do not accept the output without review. I trace the call chain and inspect the diff. I check types, permissions, null values, and error paths. Then I run the relevant tests and build. For security or payment code, I keep changes small and verify the server-side rules. These tools save time, but I own the final decision.

### 业务问题

Question: How do you solve a business problem when the requirement is unclear?

Answer:

I ask who has the problem, what happens today, and what result the business wants. I also ask about rules, exceptions, deadlines, and legal or security limits. Then I write a few examples and confirm them with the business owner.

I compare possible solutions by user value, cost, and risk. I prefer a small first release when we still have open questions. After release, I check the agreed business measure and user feedback. That tells us whether to continue, change the solution, or stop.

### 面向 Payment 业务：旧代码重构与迁移

Question: How would you refactor and migrate legacy code in a payment system?

Answer:

I would first map the payment flow, business rules, dependencies, failure cases, and audit needs. I would use approved, masked production metrics and safe logs to understand current behavior. Before changing logic, I would add tests around important cases such as duplicate requests, retries, timeouts, refunds, and partial failures.

I would migrate in small steps. A clear interface can separate the old code from the new code. A feature flag can send a small amount of traffic to the new path. A shadow comparison may compare inputs, decisions, and results, but it must never send a second charge. Reconciliation must confirm that orders, payments, and ledger records match.

The release needs access control, safe logs, monitoring, alerts, and a tested rollback plan. I would increase traffic only when technical and business measures are healthy. Old code should be removed after the migration is stable and the required audit records are kept.
