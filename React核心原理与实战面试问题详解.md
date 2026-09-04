# React 核心原理与实战面试问题详解

> 本文围绕四个主题整理：React 解决的核心问题、React 在日常工作中的应用、React 源码原理、Class 组件与函数组件的区别。每个主题包含 3 道面试题。
>
> 回答建议：先用“30 秒回答”给出结论，再根据面试官追问展开原理、项目例子和取舍。公开行为以当前 React 19.2 官方文档为基线，源码示例钉在 19.2.8 稳定标签；内部函数名和文件结构不是公开 API，切换版本时应重新核对。

## 目录

- [一、React 解决的核心问题](#一react-解决的核心问题)
- [二、React 在日常工作中的应用](#二react-在日常工作中的应用)
- [三、React 源码与核心机制](#三react-源码与核心机制)
- [四、Class 组件与函数组件的区别](#四class-组件与函数组件的区别)
- [五、结合简历的 React 成就案例](#五结合简历的-react-成就案例)
- [六、官方资料索引](#六官方资料索引)
- [七、快速复习版](#七快速复习版)

---

## 一、React 解决的核心问题

### 问题 1：你认为 React 解决的最大问题是什么？

#### 30 秒回答

React 解决的最大问题，不是“让 DOM 操作变快”，而是**在复杂交互中，让界面能够稳定地与状态保持一致，并让这套关系可以被拆分、组合和维护**。

传统命令式开发需要开发者自己描述每一步 DOM 修改：什么时候隐藏按钮、什么时候更新文本、什么时候删除旧节点。页面状态一多，很容易漏掉某个分支。React 改成声明式思路：开发者描述“当前状态下界面应该是什么样”，React 负责完成从上一次界面到下一次界面的更新。可以把它概括为：

```text
UI = f(state, props, context)
```

#### 详细回答

假设一个查询流程存在 `idle`、`loading`、`success` 和 `error` 四种请求状态，其中 `success` 又可以派生出“有数据”和 `empty` 两种界面。命令式代码往往散落着大量操作：

```js
button.disabled = true;
loading.style.display = 'block';
error.style.display = 'none';
list.innerHTML = '';
```

请求成功、失败、重试和筛选条件变化时，都要保证这些 DOM 操作以正确顺序执行。只要漏掉一句，界面就可能同时出现加载动画和错误提示，或者数据已经变化但页面仍显示旧结果。

React 的思路是先把业务状态建模，再根据状态返回界面：

```tsx
type ViewState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; users: User[] }
  | { status: 'error'; message: string };

function UserPanel({ state }: { state: ViewState }) {
  if (state.status === 'idle') return <p>请输入查询条件</p>;
  if (state.status === 'loading') return <Spinner />;
  if (state.status === 'error') return <ErrorMessage message={state.message} />;
  if (state.users.length === 0) return <Empty />;
  return <UserList users={state.users} />;
}
```

这样做带来三个主要价值：

1. **降低同步成本。** 开发者维护的是状态以及状态到 UI 的映射，不必手工维护每个 DOM 节点的历史。
2. **提高可组合性。** 页面被拆成组件，组件通过 props、state 和 context 组合，可在多个页面复用。
3. **提高可预测性。** 在渲染保持纯净的前提下，相同输入应得到相同的界面描述，更容易测试和排查问题。

不过 React 没有消除复杂度，而是把复杂度从“如何修改 DOM”转移到了“如何设计状态、组件边界和数据流”。状态设计混乱时，React 项目仍然会难以维护。

#### 常见误区与追问

- **误区：React 最大的价值就是 Virtual DOM。** Virtual DOM 是实现声明式更新的一种手段，不是产品价值的全部。
- **误区：用了 React 就不需要考虑 DOM。** 焦点、测量、滚动、第三方控件等场景仍需通过 ref 与真实 DOM 协作。
- **追问：React 不负责什么？** React 主要负责 UI。路由、数据获取、缓存、构建、服务端渲染和全局状态方案通常由框架或生态工具补齐。

---

### 问题 2：React 的声明式更新和 Virtual DOM 是什么关系？Virtual DOM 一定比直接操作 DOM 快吗？

#### 30 秒回答

声明式是开发模型。React 元素是组件返回的期望 UI 描述，Fiber 则是协调器内部表示节点和工作的数据结构。更新时，协调器用新的 React 元素对照当前 Fiber 子节点，构建或复用 work-in-progress Fiber，并记录需要提交到宿主环境的变更，再由 React DOM 修改真实 DOM。它不保证求得理论上的最小编辑集。

“Virtual DOM”是对内存中 UI 描述的口语化统称。面试中最好把 React 元素和 Fiber 分开说明：元素描述“希望渲染什么”，Fiber 除了关联元素，还承载状态、更新队列、树关系、优先级和提交标记。

Virtual DOM **不保证在所有场景下都比手写 DOM 更快**。一段精确、简单的原生 DOM 更新可能更快，因为它不需要创建元素对象和协调树。React 的优势是以可接受、可预测的更新成本，换取复杂应用的正确性、可维护性和跨平台抽象。

#### 详细回答

一次典型更新可以概括为：

```text
状态变化
  → 组件重新计算 React 元素
  → 协调器以新元素对照 current Fiber，构建/复用 work-in-progress Fiber
  → 标记插入、更新、删除等副作用
  → commit 阶段修改 DOM
```

这里有两个不同的成本：

- **Render/Reconciliation 成本**：执行组件、创建元素、比较树和生成变更标记，主要发生在 JavaScript 中。
- **Commit 成本**：实际插入、修改或删除 DOM，可能进一步引发布局和绘制。

React 可以避免很多不必要的真实 DOM 修改，但“没有改 DOM”不等于“没有工作”。父组件重新渲染时，子组件函数可能仍被执行；只有经过比较后，React 才知道宿主节点是否需要变化。

React 的协调采用启发式规则，而不是求解任意两棵树之间理论上最少的编辑步骤。最重要的身份判断因素是元素的**类型、`key` 和在父节点中的位置**。这使常见更新可以高效完成，但也要求开发者提供稳定、正确的 `key`。

#### 面试中的完整判断

如果面试官问“React 性能为什么好”，更准确的回答是：

1. 声明式模型让 React 可以统一调度更新。
2. 协调过程尽量只提交必要的宿主节点变更。
3. Fiber 和优先级机制允许 React 对渲染工作进行拆分、恢复或放弃，优先响应更紧急的交互。
4. 批处理可以合并同一批次内的多次状态更新，减少重复渲染。
5. 最终性能仍取决于组件结构、状态位置、计算量、列表规模和浏览器渲染成本。

#### 常见误区与追问

- Virtual DOM 不是浏览器 DOM 的完整复制，也不是把整棵真实 DOM 每次重建一遍。
- Fiber 的可中断主要针对 render 阶段；commit 阶段要保持一致性，不能随意中断。
- `React.memo` 只是在 props 浅比较满足条件时尝试跳过一次组件渲染，不会自动解决状态设计、Context 广播或昂贵 DOM 布局问题。

---

### 问题 3：组件化和单向数据流为什么能提升大型前端项目的可维护性？它们有什么代价？

#### 30 秒回答

组件化把页面拆成职责清晰、可独立理解和测试的单元；单向数据流让数据通常从父组件通过 props 向下传递，子组件通过回调表达事件。这样数据来源和变化路径更容易追踪。

它们的代价是需要认真设计组件边界和状态归属。拆得过细会增加跳转和参数传递，抽象过早会产生“大而全”的公共组件，全局状态使用过度则会让任何修改都影响大范围组件。

#### 详细回答

一个好的 React 组件通常同时满足以下条件：

- 有明确的业务或展示职责；
- 对外接口通过 TypeScript props 表达；
- 不直接修改父组件数据；
- 对加载、错误、空数据、禁用和权限等状态有明确处理；
- 能独立测试关键行为，而不依赖完整页面才能运行。

状态应该放在**能够拥有它的最低公共祖先**，而不是默认放到全局：

```text
URL 状态      搜索词、分页、排序、Tab，可分享和回退
服务端状态    接口数据、缓存、失效、重试
跨页面状态    登录用户、主题、全局权限
页面状态      当前弹窗、选中项、编辑流程
组件状态      输入焦点、展开折叠、局部临时值
```

这种划分可以避免两类问题：

1. **同一事实有多个来源。** 例如 `items` 已经能推导出 `total`，却又把 `total` 保存为独立 state，二者可能不同步。
2. **状态范围过大。** 一个只在弹窗内部使用的输入值进入全局 store，可能导致无关页面订阅和额外维护成本。

组件复用也不是越多越好。真正适合抽象的是稳定、重复出现的行为或结构，例如表单字段协议、权限按钮、分页表格和反馈状态。如果两个页面只是外观相似但业务规则不同，强行合并通常会产生大量布尔参数和条件分支。

#### 常见误区与追问

- **Prop drilling 一定不好吗？** 不是。两三层明确传递通常比隐式全局依赖更容易理解。只有跨越很多无关层级时，才考虑组合、Context 或状态库。
- **Context 是全局状态库吗？** Context 负责传递值，不自动提供细粒度订阅、缓存、异步状态机或调试能力；Provider 的 value 变化还可能让消费者重新渲染。
- **展示组件不能有 state 吗？** 可以。组件是否拥有局部交互状态取决于职责，不应机械地按“容器/展示”二分。

---

## 二、React 在日常工作中的应用

### 问题 4：在实际工作中，你会怎样设计一个新的 React 业务模块？

#### 30 秒回答

我不会从写 JSX 开始，而是先确定用户流程、状态模型、接口契约和异常分支，再划分组件与状态边界。实现时会区分 URL 状态、服务端状态、页面状态和组件局部状态，把用户事件放在事件处理函数中，把与外部系统的同步放在 Effect 或框架提供的数据层中。最后通过类型检查、测试、性能分析和可访问性检查完成验证。

#### 详细回答

以“用户管理列表”模块为例，我通常按下面的顺序设计。

##### 1. 明确业务状态，而不只是正常页面

至少列出：

- 首次加载、刷新加载和提交加载；
- 有数据、无数据、接口失败和部分失败；
- 无权限、登录过期和账号禁用；
- 筛选、分页、排序和浏览器前进后退；
- 创建、编辑、删除、重复提交和并发修改。

##### 2. 明确状态归属

- 搜索词、页码和排序放进 URL，使页面可分享且支持返回；
- 用户列表属于服务端状态，由路由数据层或查询缓存工具管理；
- 当前编辑对象和弹窗开关属于页面状态；
- 输入框焦点、折叠状态属于组件局部状态；
- 当前用户和权限属于应用级上下文，但最终权限仍由服务端校验。

##### 3. 划分组件边界

```text
UserManagementPage
├── UserFilters
├── UserTable
│   └── UserRow
├── Pagination
└── UserEditorDialog
```

页面组件负责组合业务；筛选、表格和弹窗各自处理一类职责。是否继续拆分，取决于复杂度、复用价值和是否能独立测试，而不是追求文件越多越好。

##### 4. 定义接口与领域类型

```ts
type UserStatus = 'active' | 'disabled';

interface UserSummary {
  id: string;
  name: string;
  email: string;
  status: UserStatus;
}

interface UserQuery {
  keyword?: string;
  status?: UserStatus;
  page: number;
  pageSize: number;
}
```

接口返回类型、表单类型和页面展示类型不一定相同。不要直接把后端任意 JSON 当作可信对象；关键数据可以在边界处做运行时校验和转换。

##### 5. 完成验证

- 单元测试状态转换、格式化和校验逻辑；
- 组件测试加载、空数据、错误、权限和用户操作；
- E2E 覆盖登录后完成一次核心业务的主路径；
- 使用 React DevTools Profiler 检查交互，不凭感觉添加 memo；
- 检查键盘操作、焦点恢复、表单标签和错误提示；
- 记录请求失败、关键行为和异常边界信息，方便线上定位。

#### 面试加分点

回答时最好结合真实项目，说清楚一个取舍。例如：“筛选条件最初放在组件 state，后来因为用户需要复制链接和返回列表时保留条件，改为由 URL 驱动。”这种信息比只背技术名词更能体现工程经验。

---

### 问题 5：`useEffect` 在日常项目中应该怎么用？为什么很多业务代码其实不需要 Effect？

#### 30 秒回答

Effect 用于让 React 与外部系统同步，例如订阅、定时器、浏览器 API、第三方控件或网络连接。由 props/state 能直接计算出的展示数据不应该再用 Effect 写入另一份 state；由一次用户操作触发的提交请求也应直接放在事件处理函数中。

判断标准是：**这段逻辑是因为组件被显示而需要同步，还是因为用户做了某个明确操作？** 前者可能是 Effect，后者通常是事件。

#### 详细回答

下面是一个不必要的 Effect：

```tsx
function ProductList({ products, keyword }: Props) {
  const [filteredProducts, setFilteredProducts] = useState<Product[]>([]);

  useEffect(() => {
    setFilteredProducts(
      products.filter(product => product.name.includes(keyword)),
    );
  }, [products, keyword]);

  return <List items={filteredProducts} />;
}
```

`filteredProducts` 可以由现有输入直接推导。上面的写法会先使用旧列表渲染并提交，再运行 Effect、设置 state、触发第二次渲染，还增加了不同步风险。应在渲染时计算；只有经过分析确认计算昂贵时再使用 `useMemo`：

```tsx
function ProductList({ products, keyword }: Props) {
  const filteredProducts = products.filter(product =>
    product.name.includes(keyword),
  );

  return <List items={filteredProducts} />;
}
```

Effect 的典型正确场景是与外部系统建立并清理同步关系：

```tsx
function ChatRoom({ roomId }: { roomId: string }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();

    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return <h2>房间：{roomId}</h2>;
}
```

如果直接在 Effect 中请求数据，还要处理竞态和卸载后的结果。一个基础写法如下：

```tsx
useEffect(() => {
  const controller = new AbortController();

  async function loadUsers() {
    try {
      const response = await fetch(`/api/users?q=${encodeURIComponent(query)}`, {
        signal: controller.signal,
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      setUsers(data);
    } catch (error) {
      if (!controller.signal.aborted) {
        setError(toErrorMessage(error));
      }
    }
  }

  loadUsers();
  return () => controller.abort();
}, [query]);
```

生产项目还要考虑缓存、请求去重、预加载、服务端渲染、失效和重试，因此通常优先使用框架的数据加载能力或成熟的服务端状态工具，而不是在每个组件里重复手写请求 Effect。

#### 常见误区与追问

- 依赖数组不是“我希望何时执行”的开关，而是 Effect 所读取的响应式值清单。
- 不应通过关闭 Hooks lint 规则来隐藏依赖问题；应重构依赖、拆分 Effect，或把事件逻辑移回事件处理函数。
- 开发环境 Strict Mode 可能额外执行一次 setup/cleanup，用于暴露清理不完整的问题；不应靠 `useRef` 标记简单绕过。
- `useLayoutEffect` 会在浏览器绘制前执行，适合需要同步测量并立即调整布局的少数场景；滥用会阻塞绘制。

---

### 问题 6：React 页面出现卡顿或大量重复渲染时，你会怎样定位和优化？

#### 30 秒回答

我会先用浏览器 Performance 和 React DevTools Profiler 复现并量化问题，确认瓶颈属于网络、JavaScript 计算、React render、DOM commit、布局绘制还是内存，而不是先到处加 `memo`。

定位到具体组件和更新来源后，再选择缩小状态影响范围、拆分组件、消除冗余 Effect、稳定必要的引用、列表虚拟化、缓存昂贵计算或降低非紧急更新优先级。优化后用同一场景重新测量，确认用户可感知指标确实改善。

#### 详细回答

##### 1. 建立可重复场景

例如明确“输入 20 个字符后列表响应超过 300ms”，记录数据量、设备、构建模式和操作步骤。开发模式、Strict Mode 和 DevTools 本身都会影响结果，最终应在接近生产的构建中复核。

##### 2. 判断瓶颈类型

- Network 面板：是否重复请求、串行瀑布或响应体过大；
- React Profiler：哪次交互触发了 commit、哪些组件耗时高、为什么渲染；
- Performance：是否有长任务、频繁样式计算、布局抖动或大量绘制；
- Memory：路由切换后订阅、定时器、DOM 或第三方实例是否仍被引用。

##### 3. 按原因优化

**状态范围过大**：输入框的每次按键如果更新页面顶层 state，整棵大树都可能参与渲染。可以把临时输入状态下沉到筛选组件，提交时再通知父层。

**重复派生状态**：删除“Effect → setState → 再渲染”的链路，直接在 render 中计算。

**昂贵计算**：确认计算确实昂贵后使用 `useMemo`；如果数据量很大，还要考虑算法、分页、Web Worker 或服务端处理。

**无意义的子组件渲染**：在子组件渲染较贵、父组件频繁更新且 props 经常相同时使用 `React.memo`。传入的新对象或函数会破坏浅比较，这时才有理由配合 `useMemo` 或 `useCallback`。

**超长列表**：优先分页；必须在一个滚动区域展示大量数据时使用虚拟列表，只渲染可视范围及缓冲区。

**紧急与非紧急更新竞争**：输入框自身更新要立即响应，大列表过滤可以使用 `useDeferredValue` 或 Transition 标记为非紧急工作。但这不会让昂贵计算凭空消失，仍需控制计算量。

**Context 更新范围太广**：拆分不同变化频率的 Context，保持 Provider value 合理稳定，或采用支持选择性订阅的状态方案。

##### 4. 验证而不是宣布成功

比较优化前后的交互延迟、commit 次数和耗时、长任务、内存曲线，并确认业务结果没有变化。微优化如果增加大量复杂度却没有可测收益，应撤回。

#### 常见误区与追问

- “重新渲染”是 React 重新执行组件以计算结果，不等于真实 DOM 一定被修改。
- `useCallback` 本身也有维护和比较成本；如果函数没有传给被 memo 的子组件，也没有作为其他 Hook 的关键依赖，通常没有必要。
- 使用数组下标作为动态列表的 `key` 可能导致状态错位，这既是正确性问题，也会干扰协调结果，不只是性能问题。

---

## 三、React 源码与核心机制

### 问题 7：从调用 `setState` 或 `setXxx` 到页面更新，React 内部大致经历了什么？

#### 30 秒回答

状态更新通常先被封装为 update 并进入更新队列，React 为它选择更新优先级（Lane），把工作向上关联到 FiberRoot，并在需要时调度根节点。随后 React 在 render 阶段构建或复用 work-in-progress Fiber 树，计算差异并记录 flags；render 成功后进入 commit 阶段，执行 DOM 变更、ref 和布局 Effect，之后再处理被动 Effect。

简化链路是：

```text
触发更新 → 入队与选择 Lane → 调度 Root
        → Render/Reconciliation → Commit → Passive Effects
```

#### 详细回答

##### 1. 触发并入队

函数组件调用 state setter 时，会走类似 `dispatchSetState` 的内部路径；Class 组件调用 `this.setState` 时，会创建 Class update。二者数据结构不同，通常会把“更新”放入对应 Fiber 的队列，并为必要工作请求调度。对于 `useState`/`useReducer` 的某些更新，在队列为空等特定条件下，React 可能提前计算下一状态；如果新旧状态以 `Object.is` 比较相同，可以走 eager bailout，不一定安排一次新的 render。业务代码不应依赖这项内部优化。

多次调用 setter 不等于立刻逐次修改当前渲染中的变量。state 是某次 render 的快照，setter 表达的是“请求下一次渲染”。同一批次中的更新可能被合并处理：

```tsx
// 当前 count 为 0：三次都读取同一个 render 快照中的 0
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);
// 下一次通常得到 1

// 更新函数会按队列顺序接收上一次计算结果
setCount(value => value + 1);
setCount(value => value + 1);
setCount(value => value + 1);
// 下一次得到 3
```

##### 2. 选择 Lane 并调度根节点

Lane 可以理解为一组用位掩码表示的更新优先级和批次信息。点击、普通更新、Transition 等工作可能进入不同 Lane。React 会把待处理 Lane 标记到 Fiber 及其祖先，并确保 FiberRoot 上存在合适的调度任务。

Lane 不是一个独立线程，也不是简单的“高、中、低”三个数字。它让 React 可以判断哪些更新应该本次处理、哪些可以稍后处理、哪些渲染结果已经过期应重新开始。

“并发渲染”通常也不是多个 JavaScript 线程同时执行组件，而是主线程上的协作式调度：render 工作可以分片并在合适时机让出主线程。它改善的是交互可响应性，不会让同一份昂贵计算自动变快。

##### 3. Render 阶段

React 以当前树为基础创建或复用 work-in-progress 树。工作大致分为：

- `beginWork`：自上而下处理当前 Fiber，执行函数组件或 Class 的 `render`，协调子节点；
- `completeWork`：自下而上完成 Fiber，准备宿主节点，并汇总子树 flags。

在并发渲染条件下，这一阶段可以让出主线程、继续、重做或放弃。因此 render 必须保持纯净，不能在其中发请求、修改 DOM 或写入外部变量，否则一次被放弃的渲染也可能留下不可撤销的副作用。

##### 4. Commit 阶段

当 work-in-progress 树完整且可提交后，React 切换到 commit。面试中可以把相关工作概括为：

- Before Mutation：在宿主变更前读取必要快照，例如 `getSnapshotBeforeUpdate`；
- Mutation：执行 DOM 插入、更新、删除以及相关 ref 解绑；
- Layout：绑定 ref，执行 `useLayoutEffect` 和相应 Class 生命周期；
- Passive：以单独流程刷新 `useEffect` 等被动 Effect 的清理和执行。

不要把 Passive 简化成“永远在浏览器绘制后运行”。非交互更新通常会先让浏览器绘制，但交互触发的 Effect 可能在绘制前运行；业务代码不应依赖这种严格先后关系。

Commit 会改变用户可见的宿主环境，为避免出现半更新界面，它不是像 render 那样可随意中断的。

#### 源码阅读入口

- `packages/react-reconciler/src/ReactFiberHooks.js`
- `packages/react-reconciler/src/ReactFiberClassUpdateQueue.js`
- `packages/react-reconciler/src/ReactFiberLane.js`
- `packages/react-reconciler/src/ReactFiberWorkLoop.js`
- `packages/react-reconciler/src/ReactFiberBeginWork.js`
- `packages/react-reconciler/src/ReactFiberCompleteWork.js`
- `packages/react-reconciler/src/ReactFiberCommitWork.js`

#### 常见误区与追问

- `setState` 不是简单的“异步函数”。更准确地说，它把更新加入队列，React 根据批处理和调度时机处理；不要依赖调用后立即读取到新值。
- Render 阶段和 commit 阶段必须区分：前者计算“要变什么”，后者执行“真正改变宿主环境”。
- React Scheduler 的任务优先级与 Fiber Lane 相互配合，但不是完全相同的一套概念。

---

### 问题 8：Fiber 是什么？React 的 Diff 和 `key` 又是怎样工作的？

#### 30 秒回答

Fiber 是 React 对树中节点和可调度工作单元的内部表示，不只对应用户组件：HostRoot、DOM 宿主节点、Fragment 和 Suspense 等也有相应 Fiber。Fiber 保存类型、`key`、父子兄弟关系、props、state、更新队列、Lane 和副作用 flags 等信息。它把原来递归、一次完成的协调工作显式化，使 React 能按单元处理、暂停和恢复 render 工作。

协调子节点时，React 主要依据元素类型、`key` 和位置判断身份。同一父节点下，稳定且唯一的 `key` 帮助 React 在增删或重排后找到原来的 Fiber，从而正确复用 DOM 与组件 state。

#### 详细回答

##### Fiber 的作用

可以把一个 Fiber 粗略理解为：

```ts
type Fiber = {
  tag: number;
  key: null | string;
  type: unknown;
  return: Fiber | null;
  child: Fiber | null;
  sibling: Fiber | null;
  pendingProps: unknown;
  memoizedProps: unknown;
  memoizedState: unknown;
  updateQueue: unknown;
  lanes: Lanes;
  flags: Flags;
  alternate: Fiber | null;
};
```

这只是用于理解的缩略结构，不应在业务代码中依赖。`return`、`child`、`sibling` 让 React 可以遍历工作树；`alternate` 连接 current 与 work-in-progress 两个版本；`lanes` 记录相关更新；`flags` 标记提交阶段要执行的工作。

所谓“双缓冲”是：屏幕上已经提交的 current 树保持稳定，React 在另一棵 work-in-progress 树上计算下一版本。成功提交后，根节点的 current 指向完成的新树。若 render 被更高优先级工作打断，未完成的 work-in-progress 不会作为半成品展示给用户。

##### Diff 的核心规则

React 不对任意树做昂贵的全局最优 Diff，而是采用面向 UI 的启发式协调：

1. 元素类型不同，通常不能直接复用原组件实例和其子树状态；
2. 同一父节点的列表中，`key` 用来表达兄弟节点身份；
3. 类型与 `key` 匹配时，React 尝试复用对应 Fiber 的身份，但组件返回的子树和宿主节点仍需继续协调，并不保证全部直接复用；
4. 无法匹配的旧节点会被标记删除，新节点会被标记插入；
5. 节点移动时，React 根据旧索引和已处理位置判断是否需要 Placement。

例如：

```tsx
users.map(user => (
  <UserRow key={user.id} user={user} />
));
```

当第一行被删除时，稳定的 `user.id` 能让后面每一行继续对应原来的组件和 state。如果使用数组下标：

```tsx
users.map((user, index) => (
  <UserRow key={index} user={user} />
));
```

删除第一项后，原来 `key="1"` 的组件可能被当成现在第二个位置的用户复用，内部输入值、选中状态或非受控 DOM 状态就可能与错误的数据对应。

##### `key` 的正确原则

- 只需在同一组兄弟节点中唯一，不要求全局唯一；
- 应来自数据的稳定 ID，不要在 render 时用 `Math.random()` 生成；
- 不应随展示字段变化，例如名称可以修改，不适合作为身份；
- 静态、永不重排且没有局部状态的列表使用下标风险较小，但稳定 ID 仍更清晰；
- 主动更换 `key` 可以让 React 把节点视为新身份，用于有意重置一棵子树的 state。

#### 源码阅读入口

- `packages/react-reconciler/src/ReactFiber.js`
- `packages/react-reconciler/src/ReactChildFiber.js`
- `packages/react-reconciler/src/ReactFiberBeginWork.js`
- `packages/react-reconciler/src/ReactFiberFlags.js`

#### 常见误区与追问

- `key` 不会作为普通 prop 自动传进组件；如业务需要 ID，应另传 `userId`。
- `key` 不只是为了消除控制台警告，它参与身份判断并影响 state 是否保留。
- Fiber 不是 Virtual DOM 的同义词。React 元素是对期望 UI 的轻量描述，Fiber 还承载工作、状态、调度和副作用信息。

---

### 问题 9：Hooks 在源码层面如何保存状态？为什么 Hooks 不能写在条件语句中？

#### 30 秒回答

函数组件本身每次 render 都会重新执行，Hooks 状态并不保存在函数局部变量中，而是保存在该组件 Fiber 的 `memoizedState` 等字段关联的 Hook 链表和更新队列中。

React 在 render 时按调用顺序遍历 Hook 节点：第一次调用对应第一个 Hook，第二次对应第二个。条件调用会让不同 render 的调用顺序错位，React 就无法知道某份状态应该对应哪个 `useState` 或 `useEffect`，所以 Hooks 必须在组件或自定义 Hook 顶层调用。

#### 详细回答

下面的代码是合法的，因为每次 render 的 Hook 顺序固定：

```tsx
function Profile() {
  const [name, setName] = useState('');       // Hook 1
  const [age, setAge] = useState(18);         // Hook 2

  useEffect(() => {                           // Hook 3
    document.title = `${name} - ${age}`;
  }, [name, age]);

  // ...
}
```

内部可以粗略理解为：

```text
Fiber.memoizedState
  → Hook 1(useState: name)
  → Hook 2(useState: age)
  → Hook 3(useEffect)
  → null
```

一个 state Hook 会保存当前状态、基础状态、尚待处理的更新队列等信息。setter 与更新队列绑定；调用 setter 后，update 通常会入队并为必要工作请求调度。满足 eager bailout 条件时，也可能不安排新的 render。下一次 render 时，React 处理满足当前 Lane 的更新，计算新的 state；优先级不足的更新可以留待以后处理。

下面的条件调用则会破坏位置映射：

```tsx
function Profile({ editable }: { editable: boolean }) {
  const [name, setName] = useState('');

  if (editable) {
    useEffect(() => {
      const unsubscribe = subscribeDraft(name);
      return unsubscribe;
    }, [name]); // 错误：常规 Hook 被放在条件分支中
  }

  const [age, setAge] = useState(18);
  // editable 从 true 变为 false 后，后续 Hook 序号改变
}
```

应保持 Hook 自身无条件调用，把条件放进 Hook 内部：

```tsx
useEffect(() => {
  if (!editable) return;
  const unsubscribe = subscribeDraft(name);
  return unsubscribe;
}, [editable, name]);
```

这里说的是 `useState`、`useEffect` 等常规 Hook。React 19 的特殊 `use` API 可以在循环和条件中调用，但仍只能在组件或 Hook 内调用，并有自己的限制；这个例外不改变常规 Hooks 的顺序规则。

##### Hooks 与闭包

每次函数组件 render 都会创建新的事件处理函数和 Effect，它们捕获本次 render 的 props/state 快照。这解释了“旧闭包”现象：

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  function increaseLater() {
    setTimeout(() => {
      setCount(count + 1); // count 来自点击发生时的 render
    }, 1000);
  }
}
```

如果更新依赖最新的待处理结果，应使用函数式更新：

```tsx
setCount(current => current + 1);
```

如果外部订阅回调确实需要读取不触发渲染的最新可变值，可以谨慎使用 ref；不要把所有 state 都搬进 ref，否则 React 不知道何时更新 UI。

#### 源码阅读入口

- `packages/react-reconciler/src/ReactFiberHooks.js`
- `packages/react-reconciler/src/ReactFiberConcurrentUpdates.js`
- `packages/react-reconciler/src/ReactFiberLane.js`

#### 常见误区与追问

- “Hook 链表”是当前源码的实现方式，不是公开 API 合约；面试回答应先解释调用顺序的语义，再谈具体字段。
- 自定义 Hook 不会共享同一份 state。每一次调用都会在调用组件的 Hook 链上创建或复用自己的节点；它共享的是状态逻辑。
- `useMemo` 和 `useCallback` 是性能提示，不应该被业务正确性依赖；React 也可能在特定情况下丢弃缓存。

---

## 四、Class 组件与函数组件的区别

### 问题 10：React Class 组件和函数组件有哪些本质区别？应该如何选型？

#### 30 秒回答

两者最终都会生成 React 元素并参与同一套协调过程，不是两种渲染引擎。主要区别在编程模型：Class 组件通过实例、`this`、对象 state 和生命周期方法组织逻辑；函数组件通过每次 render 的状态快照与 Hooks 按“相关业务逻辑”组织状态和副作用。

官方仍支持 Class 组件，但新代码通常优先函数组件。它更容易复用状态逻辑，能使用 Hooks 和现代 React 能力，也减少了 `this` 绑定与生命周期拆分。现有稳定 Class 代码无需仅为追求形式而一次性重写；可以在功能改动时渐进迁移。

#### 详细对比

| 维度 | Class 组件 | 函数组件 |
|---|---|---|
| 基本模型 | React 创建并保留类实例，调用 `render()` | React 每次渲染重新调用函数 |
| Props | `this.props` | 函数参数 |
| State | `this.state`，通常是一个对象 | `useState`、`useReducer` 等 Hook |
| State 更新 | `this.setState(partial)` 对对象 state 做浅合并 | `useState` setter 替换该 state 值，不自动合并对象 |
| 生命周期/副作用 | `componentDidMount`、`componentDidUpdate`、`componentWillUnmount` 等 | `useEffect`、`useLayoutEffect`，按同步过程组织 |
| 逻辑复用 | HOC、render props、继承（通常不推荐继承） | 自定义 Hook、普通函数、组件组合 |
| Context | `static contextType` 一次直接读取一个 Context，或 Consumer | `useContext` 可读取多个 Context |
| Ref | 父级传入的 `ref` 指向类实例，不会成为普通 `this.props.ref` | React 19 可把 `ref` 作为 prop 接收；必要时用 `useImperativeHandle` 限制暴露能力 |
| 性能跳过 | `shouldComponentUpdate`、`PureComponent` | `React.memo`，配合必要的 `useMemo`/`useCallback` |
| 错误边界 | 可用 `getDerivedStateFromError`、`componentDidCatch` 实现 | 当前没有直接等价的函数组件错误边界 API |
| `this` | 需理解实例和方法绑定 | 没有组件实例 `this` |
| 状态读取 | 实例字段通常指向最新已提交 state | 回调捕获某一次 render 的 state 快照 |

Class 的对象 state 更新示例：

```tsx
this.state = { name: 'Ray', age: 18 };
this.setState({ age: 19 });
// name 通常仍保留，因为 setState 合并这部分对象
```

函数组件需要显式合并同一个对象 state：

```tsx
const [user, setUser] = useState({ name: 'Ray', age: 18 });
setUser(current => ({ ...current, age: 19 }));
```

也可以把独立变化的值拆成多个 state，或者在状态转换复杂时使用 `useReducer`。

#### 选型结论

- 新业务默认使用函数组件；
- 已有 Class 组件如果稳定且没有功能改造需求，可以继续维护；
- 团队需要使用 Hooks 或现代框架能力时，按模块渐进迁移；
- 项目需要自行实现错误边界时，保留一个小型 Class Error Boundary 完全合理；
- 不应声称“函数组件天生一定更快”。性能主要由状态范围、渲染成本、更新频率和具体优化决定。

---

### 问题 11：怎样把 Class 生命周期迁移到 Hooks？`useEffect` 等于三个生命周期的组合吗？

#### 30 秒回答

`useEffect` 可以覆盖很多挂载、更新和卸载场景，但不能简单理解为三个生命周期方法的机械合并。生命周期方法围绕“组件处于哪个阶段”组织代码，Effect 围绕“一个外部同步过程如何开始、重新同步和停止”组织代码。

迁移时应先按业务关注点拆分原生命周期，再决定哪些代码属于 render 计算、用户事件、Effect 或 layout Effect，而不是把整个 `componentDidMount` 和 `componentDidUpdate` 原样塞进一个大 Effect。

#### Class 示例

```tsx
class ChatRoom extends React.Component<{ roomId: string }> {
  componentDidMount() {
    chat.connect(this.props.roomId);
    analytics.trackRoom(this.props.roomId);
  }

  componentDidUpdate(prevProps: { roomId: string }) {
    if (prevProps.roomId !== this.props.roomId) {
      chat.disconnect(prevProps.roomId);
      chat.connect(this.props.roomId);
      analytics.trackRoom(this.props.roomId);
    }
  }

  componentWillUnmount() {
    chat.disconnect(this.props.roomId);
  }

  render() {
    return <Room roomId={this.props.roomId} />;
  }
}
```

#### 函数组件迁移

```tsx
function ChatRoom({ roomId }: { roomId: string }) {
  useEffect(() => {
    chat.connect(roomId);
    return () => chat.disconnect(roomId);
  }, [roomId]);

  useEffect(() => {
    analytics.trackRoom(roomId);
  }, [roomId]);

  return <Room roomId={roomId} />;
}
```

拆成两个 Effect 的原因是它们代表两个独立同步过程。聊天连接有对称的连接与断开；埋点没有相同的清理方式。未来其中一个依赖变化时，不会迫使另一个逻辑一起修改。

#### 常见映射与边界

- `componentDidMount` + 依赖变化时的 `componentDidUpdate` + `componentWillUnmount`：常可重构为一个带 cleanup 的 `useEffect`；
- DOM 测量、需要在绘制前同步调整：可能使用 `useLayoutEffect`；
- `shouldComponentUpdate` / `PureComponent`：语义上接近 `React.memo`，但比较位置和 Hook 依赖仍需单独设计；
- `getDerivedStateFromProps`：先检查是否能在 render 中直接计算、提升 state 或用 `key` 重置，而不是寻找一个 Effect 替代；
- `getSnapshotBeforeUpdate`：没有简单的一行 Hook 等价写法，需要按读取 DOM 快照的具体目的重新设计；
- `componentDidCatch` / `getDerivedStateFromError`：当前仍需要 Class 错误边界或使用封装好的错误边界组件。

#### 常见误区与追问

- `useEffect(fn, [])` 只表示 Effect 不因响应式依赖变化而重新同步，不承诺在组件整个生命期只执行一次。组件重新挂载、开发环境 Strict Mode 检查，以及 React 19.2 的 `<Activity>` 从 `hidden` 恢复到 `visible` 等情况，都可能重建这个同步过程；`Activity` 还可以在此期间保留组件 state。
- cleanup 不只在卸载时执行。依赖变化后，新 Effect 执行前也会先清理上一次同步。
- Effect 只在客户端运行，不会在服务端渲染期间执行。
- 如果逻辑由点击、提交等明确事件触发，应放在事件处理函数，不要通过设置 flag 再让 Effect 观察它。

---

### 问题 12：为什么函数组件容易出现“闭包拿到旧值”，而 Class 组件常能读取最新值？迁移时如何避免问题？

#### 30 秒回答

函数组件每次 render 都是一次独立函数调用，事件处理器和异步回调会闭包捕获那一次 render 的 props/state，所以它们看到的是状态快照。Class 方法通常通过 `this.state` 读取同一个实例当前的字段，因此异步回调执行时常会读到较新的值。

这不是函数组件缺陷，而是更明确的时间语义。解决方式取决于需求：基于最新结果更新 state 用函数式更新；Effect 声明完整依赖；异步结果要绑定请求身份或支持取消；React 19.2 中由 Effect 触发且需要读取最新值的非响应式逻辑可考虑 `useEffectEvent`；通用命令式场景才谨慎使用 ref。

#### 对比例子

函数组件：

```tsx
function FunctionCounter() {
  const [count, setCount] = useState(0);

  function showLater() {
    setTimeout(() => {
      alert(count); // 显示点击按钮那一次 render 的 count
    }, 1000);
  }

  return (
    <>
      <button onClick={() => setCount(value => value + 1)}>+1</button>
      <button onClick={showLater}>稍后显示</button>
    </>
  );
}
```

Class 组件：

```tsx
class ClassCounter extends React.Component<{}, { count: number }> {
  state = { count: 0 };

  showLater = () => {
    setTimeout(() => {
      alert(this.state.count); // 执行时读取实例当前的 state
    }, 1000);
  };

  render() {
    return (
      <>
        <button onClick={() => this.setState(s => ({ count: s.count + 1 }))}>
          +1
        </button>
        <button onClick={this.showLater}>稍后显示</button>
      </>
    );
  }
}
```

两段代码的语义不同。面试时不应笼统地说哪一种“更正确”，而应先回答产品需要的是“点击时的值”还是“回调执行时的最新值”。

#### 常用解决方式

##### 1. 更新依赖最新 state：使用函数式更新

```tsx
setCount(current => current + 1);
```

##### 2. Effect 使用了响应式值：声明完整依赖

```tsx
useEffect(() => {
  const subscription = subscribe(userId);
  return () => subscription.unsubscribe();
}, [userId]);
```

##### 3. 搜索请求可能乱序：取消旧请求或校验请求身份

当关键词从 `a` 快速变为 `ab` 时，旧请求可能后返回。应使用 `AbortController`、请求序号，或由查询工具管理竞态，而不是只修复闭包表象。

##### 4. Effect 发出的事件需要最新值，但不应导致重新订阅：使用 `useEffectEvent`

```tsx
const onConnected = useEffectEvent(() => {
  showNotification('连接成功', theme); // 总能读取最新 theme
});

useEffect(() => {
  const connection = createConnection(roomId);
  connection.on('connected', onConnected);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]); // theme 变化不会让连接重建
```

Effect Event 只适合概念上由 Effect 发出的事件，应在同一组件或自定义 Hook 中声明和调用。不要用它逃避本来就应该声明的依赖，也不要用它代替普通用户事件处理函数。

##### 5. 通用外部回调需要最新可变值且不驱动 UI：谨慎使用 ref

```tsx
const latestValueRef = useRef(value);

useEffect(() => {
  latestValueRef.current = value;
}, [value]);
```

使用 ref 前应确认这个值不直接决定 UI；否则它应该是 state。还要留意 ref 在 Effect 更新前可能存在的时序窗口，优先使用更符合具体场景的事件、依赖或 Effect Event 模型。

#### 渐进迁移建议

1. 先补充测试，记录 Class 组件的当前行为；
2. 按 state、订阅、请求、DOM 操作和事件拆分职责；
3. 删除可由 props/state 直接推导的冗余 state；
4. 将复杂状态转换放入 `useReducer`，将可复用同步逻辑抽成自定义 Hook；
5. 检查 Effect 依赖、cleanup、请求竞态和 Strict Mode 下的行为；
6. 使用 Profiler 比较迁移前后，而不是假设函数组件一定更快；
7. 小批量上线，避免在没有业务价值的情况下整库重写。

#### 常见误区与追问

- Class 也会有异步竞态、过期请求和错误的生命周期判断，并不是天然没有“旧数据”问题。
- 把所有变量塞入 ref 虽然能读到最新值，却绕开 React 的更新机制，可能让界面不刷新。
- 闭包快照有时正是需要的行为，例如提交订单时应保留用户点击确认那一刻的参数，而不是请求发送前被其他操作改过的值。

---

## 五、结合简历的 React 成就案例

### 简历专项问题：在 React 应用中，你最有成就感的开发内容是什么？

#### 精简回答（约 1 分钟）

我最有成就感的不是某一个视觉复杂的页面，而是在最近的会员业务项目中，把 React 管理后台里反复出现的表单、筛选、弹窗和状态反馈沉淀成可复用能力，同时通过 TypeScript 约束组件入参和接口数据。

我是这个项目的前端主责，React 后台覆盖会员权益、优惠券、业务配置、复杂表单和数据看板。公共能力需要在多个业务模块中复用，又不能把不同业务强行塞进一个组件。最终这些工作支撑了小程序和后台的持续迭代。整个项目累计交付 100+ 页面及业务模块、覆盖 1 万+会员用户，并保持每周一次的版本上线节奏。这里的数字属于小程序和后台整体项目，不是 React 后台单独的数据。

#### STAR 详细回答（约 3～4 分钟，可按追问拆分）

**S——项目背景：**

最近一个项目同时包含面向会员的微信小程序和面向运营人员的 React 管理后台。后台使用 React、TypeScript 和 Ant Design，业务包括会员权益、优惠券派发与核销、活动及业务配置、用户管理、复杂表单和数据统计。项目迭代频率高，需要保持每周一次的版本上线节奏。

随着模块增加，很多页面都会出现表单、筛选区、弹窗、加载、空数据、失败和无权限等相似结构，但会员、优惠券等模块的业务规则又不相同。如果每个页面各自实现，容易产生重复代码，也会让交互和异常处理不一致；如果过度抽象，又会形成充满条件分支的“大而全”组件。

**T——我的任务：**

作为前端主责，我既要完成业务页面和交互，也要让后续需求可以稳定、持续地交付。我的重点任务包括：

- 找出多个模块中真正稳定、重复的结构和行为；
- 设计可复用但不过度承载业务规则的公共组件；
- 通过 TypeScript 明确组件与接口的数据边界；
- 统一处理加载、空数据、失败、登录失效和无权限等页面状态；
- 与产品、设计和后端完成需求确认、接口联调、上线及问题闭环。

**A——我的实现：**

第一，我先按用户流程和组件职责拆分页面，而不是看到界面相似就直接抽象。表单、筛选、弹窗和状态反馈中的稳定部分进入公共组件，会员权益、优惠券等具体规则继续留在各自业务模块中。这样既能复用，也避免公共组件出现大量只服务于某个页面的判断。

第二，我使用 TypeScript 定义组件 props、事件回调和接口数据类型，明确必填项、可选项及状态值。这样可以尽量在开发和联调阶段发现字段缺失、类型不一致和错误传参，而不是等到线上才暴露问题。

第三，我把正常结果之外的状态也当作组件接口的一部分，处理加载、空数据、请求失败、禁用和无权限等情况。在登录与权限方面，前端请求层预校验 JWT 状态，根据 RBAC 结果控制路由和操作入口；同时明确前端控制只是交互层，最终认证和鉴权仍由服务端负责。

第四，我参与接口契约确认和联调，并在修改后检查类型、权限、空值和异常分支，执行类型检查、ESLint、构建及接口回归。我的角色是前端主责并参与 Java 接口设计与联调，不会把整个前后端系统都描述成个人独立完成。

**R——最终结果：**

这些公共能力在多个业务模块中复用，支持了 React 管理后台的持续扩展，也让页面交互和状态处理更一致。小程序与后台整体项目累计交付 100+ 页面及业务模块，覆盖 1 万+会员用户，并保持每周一次的版本上线节奏。

我最有成就感的地方，是工作结果不只解决了当时的一个页面，而是让后续多个模块更容易开发和维护。它体现了 React 的组件化价值，也体现了我从需求、交互、组件设计、接口联调到上线排障的完整交付能力。

#### 面试官可能追问

##### 追问 1：这里面哪些是你个人完成的，哪些是团队成果？

我的个人贡献主要是前端主责、React 后台页面与交互开发、公共组件和状态处理、前端权限、接口联调及上线问题闭环。产品规则、视觉设计、服务端接口和最终鉴权是与产品、设计及后端协作完成的。`100+` 页面及业务模块、`1 万+`会员用户和每周发布是整个小程序与后台项目的结果，不能全部归因于 React 后台或我个人。

##### 追问 2：公共组件最难的地方是什么？

最难的不是把重复 JSX 搬到一个文件，而是确定抽象边界。我会抽取稳定的结构和行为，并通过 props、回调和组合能力开放必要扩展；具体业务规则仍放在业务模块中。如果一个公共组件需要越来越多布尔参数才能适配页面，通常说明它承担了过多职责，需要拆分或退回业务层。

##### 追问 3：为什么这能体现 React 能力？

React 提供了组件组合、单向数据流和基于状态声明 UI 的基础。我把表单、筛选、弹窗和反馈状态设计成职责清晰的组件，通过 props 和事件连接业务页面，再用 TypeScript 固化边界。成就并不是“使用了 React”本身，而是利用这些能力控制多模块项目的复杂度。

##### 追问 4：有没有明确的性能或效率提升数据？

简历能够确认的是项目整体的页面与模块数量、用户覆盖和发布节奏，没有记录公共组件具体节省了多少工时。因此面试时应说明“减少重复实现、提高一致性”这类可解释的定性结果，不编造百分比或耗时数据。如果以后能从代码复用率、缺陷数量或交付周期中取得可靠数据，再补充量化结果。

#### 备用技术型案例：医学临床系统的配置化表单编辑器

如果面试官更关注一个具体、具有技术设计特点的 React 功能，可以补充下面这个案例：

> 在医学临床数据管理系统中，我负责前端设计和核心模块，使用 React、Redux 和 Material UI 开发项目管理、进度跟踪、临床数据展示及表单模板库。其中最有代表性的功能是表单编辑器：我把表单组件配置保存为 JSON，并支持部分组件拖放，让业务人员可以组合表单。它把“每种表单都开发一个固定页面”转成“由配置描述并生成表单”，更能发挥 React 组件化和声明式渲染的价值。我还参与 Node.js、Express 和 MongoDB 接口及相关功能的联调，但主要贡献是 React 前端和核心模块，不能把整个系统说成个人独立完成。

这个案例适合展开配置驱动渲染、Redux 跨模块状态和拖放后的组件身份问题。简历没有记录具体节省工时或性能比例，因此回答时同样不要虚构量化结果，只强调减少重复开发和提高模板复用能力。

#### 简历事实口径

- 微信小程序使用微信小程序相关技术与 TypeScript，不能说成由 React 开发；React 对应的是 B 端管理后台。
- `100+` 页面及业务模块、`1 万+`会员用户、每周发布一次，是小程序和管理后台整体项目口径。
- 小程序分包、按需加载、首页请求合并属于小程序性能工作，不应包装成 React 后台成果。
- 前端负责 JWT 状态预校验及按 RBAC 结果控制界面，服务端负责最终认证与鉴权。
- 医学临床表单编辑器有 JSON 配置和部分组件拖放的简历依据，但没有量化结果。

简历依据：[高级前端开发工程师简历](./萧嘉磊-高级前端开发工程师-2026.md)与[全栈开发工程师简历](./萧嘉磊-全栈开发工程师-2026新版.md)。

---

## 六、官方资料索引

### React 官方文档

- [Thinking in React](https://react.dev/learn/thinking-in-react)
- [Managing State](https://react.dev/learn/managing-state)
- [Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [Render and Commit](https://react.dev/learn/render-and-commit)
- [State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)
- [React Component API](https://react.dev/reference/react/Component)
- [React Versions](https://react.dev/versions)
- [React 19](https://react.dev/blog/2024/12/05/react-19)
- [React 19.2](https://react.dev/blog/2025/10/01/react-19-2)
- [`useEffectEvent`](https://react.dev/reference/react/useEffectEvent)
- [`Activity`](https://react.dev/reference/react/Activity)

### React 19.2.8 源码入口

- [facebook/react v19.2.8](https://github.com/facebook/react/tree/v19.2.8)
- [ReactFiberWorkLoop.js](https://github.com/facebook/react/blob/v19.2.8/packages/react-reconciler/src/ReactFiberWorkLoop.js)
- [ReactFiberLane.js](https://github.com/facebook/react/blob/v19.2.8/packages/react-reconciler/src/ReactFiberLane.js)
- [ReactFiberHooks.js](https://github.com/facebook/react/blob/v19.2.8/packages/react-reconciler/src/ReactFiberHooks.js)
- [ReactChildFiber.js](https://github.com/facebook/react/blob/v19.2.8/packages/react-reconciler/src/ReactChildFiber.js)
- [ReactFiberCommitWork.js](https://github.com/facebook/react/blob/v19.2.8/packages/react-reconciler/src/ReactFiberCommitWork.js)

---

## 七、快速复习版

1. React 的核心价值是让复杂 UI 与状态保持一致，并通过组件化提升维护性，不是保证 DOM 操作永远最快。
2. 组件返回 React 元素；协调器用新元素对照 current Fiber 构建 work-in-progress Fiber，二者不是同一个概念。
3. 状态尽量放在最低必要范围，避免重复 state 和无边界的全局状态。
4. Effect 用于与外部系统同步；派生数据在 render 中计算，用户动作放在事件中。
5. 性能优化先测量，再处理状态范围、计算、列表、Context 和非紧急更新。
6. 更新链路：入队 → Lane → 调度 → render/协调 → commit → 被动 Effect。
7. Fiber 承载组件关系、状态、工作优先级和副作用；render 可重做，commit 不可随意中断。
8. 类型、`key` 和位置共同决定身份；稳定 `key` 关系到 state 是否正确保留。
9. Hooks 状态保存在 Fiber 关联的 Hook 链与队列中，调用顺序必须稳定。
10. 新代码优先函数组件，旧 Class 可渐进维护；两者没有“函数组件必然更快”的结论。
11. Effect 按同步过程组织，不是生命周期方法的机械翻译。
12. 函数组件闭包读取 render 快照；根据需求选择函数式更新、完整依赖、取消请求或 ref。
