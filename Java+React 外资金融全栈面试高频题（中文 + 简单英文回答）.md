下面是「Java + React 外资金融全栈」高频面试题，每题先给中文思路，再给简短英文回答，方便直接背框架。

## 项目与离职原因

### 1. Tell me about yourself.
中文：我有多年全栈开发经验，主要做 Java 后端和 React 前端，参与过 B 端运营后台、微信小程序和微服务项目，熟悉需求分析、接口设计、联调测试和上线排障。

**English:** I have several years of full-stack experience. I mainly work with Java and React. I have built B-end systems, WeChat mini-programs, and microservices. I am familiar with the whole development cycle, from requirement analysis to production support.

### 2. Why did you leave your last job?
中文：项目阶段结束后，我希望寻找更稳定、技术挑战更强的机会，也希望长期在金融或外资团队发展，继续提升全栈和工程能力。

**English:** After the project phase ended, I wanted to find a more stable opportunity with stronger technical challenges. I hope to build my career in a financial or international team and keep improving my full-stack skills.

注意：不要说前公司坏话，也不要只说“工资低”。

## Java、Spring Boot 与数据库

### 3. 一笔支付怎么保证不重复扣款？
中文：前端按钮防重复只是辅助。后端要用唯一业务单号做幂等，数据库加唯一索引；处理前检查状态，必要时加分布式锁或乐观锁；调用渠道超时后先查询结果，不能盲目重试。

**English:** Front-end protection is not enough. The backend should use a unique business ID for idempotency and add a unique database index. We check the payment status before processing. If needed, we use a distributed lock or optimistic lock. If the channel call times out, we query the result first instead of retrying blindly.

### 4. @Transactional 什么时候会失效？
中文：常见情况有方法不是 public、异常被捕获、抛出检查异常但没配置 rollbackFor、类内部调用、对象不是 Spring 管理，以及数据库引擎不支持事务。

**English:** It may fail when the method is not public, the exception is caught, a checked exception is not configured for rollback, the method is called inside the same class, the object is not managed by Spring, or the database does not support transactions.

### 5. 微服务怎么做分布式事务？
中文：优先把业务设计成单服务本地事务。跨服务时可以用最终一致性：本地事务、事件或消息、消费端幂等、失败重试、死信和对账补偿。强一致场景才考虑 Seata 等方案。

**English:** We should first design the business so it can use a local transaction. For cross-service consistency, we often use eventual consistency: local transactions, events or messages, idempotent consumers, retries, dead-letter handling, reconciliation, and compensation. Strong consistency may require solutions such as Seata.

### 6. Redis 缓存和数据库不一致怎么办？
中文：常用 Cache Aside：更新数据库后删除缓存，而不是直接更新缓存。可以设置过期时间，再配合延迟双删、消息重试或订阅数据库变更。还要接受短暂不一致，并用对账兜底。

**English:** We often use the Cache Aside pattern: update the database first, then delete the cache instead of updating it directly. We also set a TTL and may use delayed double deletion, message retries, or database change capture. Some temporary inconsistency is acceptable, and reconciliation is the final safeguard.

### 7. 慢 SQL 怎么排查？
中文：先看执行计划，确认有没有走索引、扫描多少行、是否产生临时表或文件排序；再检查索引失效、关联过多、分页太深和数据量增长，最后优化索引、改写 SQL 或增加分页限制。

**English:** First, I check the execution plan: whether indexes are used, how many rows are scanned, and whether there are temporary tables or file sorting. Then I check index failure, too many joins, deep pagination, and data growth. Finally, I improve indexes, rewrite the SQL, or limit pagination.

### 8. JVM 内存溢出怎么排查？
中文：先保留堆 dump 和日志，用 MAT 或 JProfiler 分析大对象和引用链，判断是内存泄漏还是堆设置太小。同时检查连接池、线程数、GC 日志和是否存在频繁 Full GC。

**English:** First, I keep the heap dump and logs. Then I use tools such as MAT to analyze large objects and reference chains. I check whether it is a memory leak or the heap is too small. I also inspect connection pools, thread counts, and GC logs.

## React 与 TypeScript

### 9. useEffect 常见坑是什么？
中文：依赖漏写或多写、对象和函数每次渲染都变化导致死循环、异步回调后组件已经卸载、清理函数没处理定时器或订阅，以及在 effect 里直接修改状态造成无限渲染。

**English:** Common problems include missing or unnecessary dependencies, changing object or function references that cause loops, updating state after the component is unmounted, and failing to clean up timers or subscriptions.

### 10. React 性能怎么优化？
中文：先用 Profiler 定位，不要盲目优化。可以使用 useMemo、useCallback、React.memo、虚拟列表、代码分割和懒加载；把大状态拆分，避免无关组件重复渲染和一次渲染大量 DOM。

**English:** I use the React Profiler first instead of guessing. I may use useMemo, useCallback, React.memo, virtual lists, code splitting, and lazy loading. I also split large state and avoid rendering too many DOM nodes at once.

### 11. React 和 Vue 有什么区别？
中文：React 更强调函数组件、不可变数据和 JSX，状态管理选择比较多；Vue 有响应式数据和模板，上手更直接。两者都能做大型应用，关键是团队规范、组件设计和工程化。

**English:** React focuses on functional components, immutable data, and JSX, with many state-management choices. Vue provides reactive data and templates, so it is easier to start with. Both can build large applications. The key is team standards, component design, and engineering practices.

### 12. TypeScript 比 JavaScript 好在哪里？
中文：它能在编译阶段发现类型错误，接口、组件属性和返回值更清晰，重构更安全，也方便团队协作。代价是前期需要定义类型和维护。

**English:** TypeScript catches type errors at compile time. It makes interfaces, component props, and return values clearer, makes refactoring safer, and improves team collaboration. The cost is extra effort to define and maintain types.

## 安全、CI/CD 与生产排障

### 13. JWT 安全要注意什么？
中文：使用 HTTPS，设置合理过期时间，服务端能吊销或刷新；不要把敏感信息放进 JWT，因为它只是编码不是加密。权限每次仍要在服务端校验，并防范重放和令牌泄露。

**English:** We use HTTPS, set a reasonable expiration time, and support token refresh or revocation on the server. We should not store sensitive data in a JWT because it is encoded, not encrypted. The backend must still check permissions and prevent token theft and replay attacks.

### 14. CI/CD 流水线一般有哪些步骤？
中文：拉取代码、安装依赖、静态检查、单元测试、打包、构建镜像、安全扫描、部署测试环境、集成或端到端测试、人工审批，最后灰度或分批上线，并准备回滚方案。

**English:** The pipeline pulls the code, installs dependencies, runs linting and unit tests, builds the package and image, performs security scans, deploys to test, runs integration or end-to-end tests, obtains approval, and then uses a canary or staged release with a rollback plan.

### 15. 线上接口突然变慢怎么办？
中文：先看影响范围、监控和告警，判断是数据库、缓存、服务、网络还是第三方依赖。查 CPU、内存、线程池、GC、慢 SQL、日志和最近发布。必要时先限流、降级或回滚恢复业务，再查根因。

**English:** First, I check the impact, monitoring, and alerts to identify whether the problem is in the database, cache, service, network, or a third-party dependency. I inspect CPU, memory, thread pools, GC, slow SQL, logs, and recent releases. If needed, I first apply rate limiting, degradation, or rollback, then investigate the root cause.

### 16. 怎么做生产变更和回滚？
中文：变更前写清楚步骤、影响范围、验证方法和回滚方案；经过审批，选择低峰窗口，先灰度并观察关键指标。出现错误率、延迟或交易异常时立即停止并回滚。

**English:** Before a change, I document the steps, impact, validation method, and rollback plan. We obtain approval, choose a low-traffic window, release gradually, and monitor key metrics. If error rates, latency, or transaction problems appear, we stop the release and roll back immediately.

## 项目深挖与软技能

### 17. 讲一个你最有成就感的项目。
中文：用 STAR 讲：背景是系统查询慢、运营效率低；任务是负责前后端核心模块；行动是拆分接口、优化 SQL、增加缓存、完善权限和测试；结果是响应时间下降、错误减少、顺利上线。

**English:** I will use STAR. The background was slow queries and low operational efficiency. I owned the core front-end and back-end modules. I split the APIs, optimized SQL, added caching, and improved permissions and tests. As a result, response time improved, errors decreased, and the release was successful.

### 18. 和 BA、QA、海外团队意见不一致怎么办？
中文：先确认共同目标和事实依据，用数据、日志、测试结果和风险说明观点；先解决业务规则和验收标准，再谈实现。无法决定时请负责人按优先级和风险拍板，并记录结论。

**English:** First, I confirm our shared goal and facts. I support my opinion with data, logs, test results, and risk analysis. We clarify business rules and acceptance criteria before discussing implementation. If we still disagree, the owner makes the final decision based on priority and risk, and we record the result.

### 19. 你的短板是什么？
中文：可以说正在补云原生和大规模高可用经验，目前在学习 Docker、Kubernetes、监控体系和容量规划，同时加强英文技术沟通。

**English:** I am improving my cloud-native and large-scale high-availability experience. I am currently learning Docker, Kubernetes, observability, and capacity planning. I am also strengthening my English technical communication.

不要说“我最大的缺点是太认真”这种套话。

### 20. Do you have any questions for us?
英文：
- What does success look like in this role in the first six months?
- Which part of the system is the team improving now?
- What are the biggest technical challenges?
- How does the team handle code review, testing, and production support?

中文：
- 这个岗位前六个月做到什么程度算成功？
- 团队目前主要在改进系统的哪一部分？
- 当前最大的技术挑战是什么？
- 团队如何做代码评审、测试和生产支持？

## 临场三句话
- **没听清：**Sorry, could you please repeat the question?
- **需要想一下：**Let me think for a second.
- **不会：**I don’t have deep hands-on experience with that, but I understand the basic concept, and I can learn it quickly.

金融岗回答时记住三个关键词：**risk（风险）、idempotency（幂等）、rollback（回滚）**。

下一步可以直接做一轮**全英文模拟面试**：我当面试官连续提问，你用英文回答，我再逐句改语法和表达。