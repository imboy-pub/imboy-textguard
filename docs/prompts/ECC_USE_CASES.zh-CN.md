# ECC 使用案例 / imboy-textguard

> 本文是 imboy-textguard 独立仓库的可复制 ECC 场景库。每个案例的 A/B/C 是三种独立工作模式，执行时只复制其中一种。
>
> **使用约定**
> - 先核对当前 HEAD、分支、工作树、未提交改动、tag 和远端状态；保留用户已有 WIP。
> - 修改前阅读 README.md、Cargo.toml、Cargo.lock、rust-toolchain.toml、CHANGELOG（若存在）、docs/verification/、docs/operations/、数据来源说明和当前测试/CI。检查当前 HEAD 是否有 AGENTS.md；若没有，不要假设存在或擅自复制另一套规则。
> - 本仓库是 Rust 文本检测服务。检测语义、规则快照、运行时准入、发布恢复和数据来源质量必须分别验收，不能互相替代。
> - 默认不得连接生产服务器、读取生产凭据、发布生产规则、切换 IMBoy Backend 模式或触碰真实用户文本；不 commit、push、合并、部署或清理生产数据。
> - 不得把检测错误、超时、过载、未就绪、规则损坏或取消转成 allow；不得自动回退到旧规则包或空规则包。
> - 词库来源、许可、人工审核和业务启用状态必须分开描述；不得自行将 review/shadow 规则提升为 block。
> - 历史 PASS 必须绑定当时的 HEAD、Cargo.lock、输入指纹和原始证据；不能直接继承为当前候选 PASS。
> - 报告实际命令、退出码、测试数、依赖锁定、候选 SHA、证据位置和未执行项。环境缺失必须标 BLOCKED/NOT RUN。
> - 下列源码路径和证据文件是当前定位锚点，不是封闭清单；每次执行必须按当前 HEAD 重新核对。
>
> **全局案例编号：ECC-001 至 ECC-133。** 本仓库维护 ECC-129～133。

## 本仓库范围

本文件包含 TextGuard 引擎、服务运行时、规则发布、词库质量和 IMBoy 消费端集成场景 5 个。

## 案例清单

| 编号 | 案例 | A 新增功能 | B 优化复审 | C 独立测试 |
|---|---|---:|---:|---:|
| ECC-129 | 文本检测引擎与 Unicode 语义治理 | 120 分钟 | 90 分钟 | 90 分钟 |
| ECC-130 | HTTP/gRPC 运行时、安全与容量治理 | 120 分钟 | 90 分钟 | 90 分钟 |
| ECC-131 | 规则包发布、CAS 与灾难恢复 | 120 分钟 | 90 分钟 | 90 分钟 |
| ECC-132 | 词库来源、质量与审核发布治理 | 120 分钟 | 90 分钟 | 90 分钟 |
| ECC-133 | IMBoy 消费端集成、部署切流与回滚治理 | 150 分钟 | 120 分钟 | 120 分钟 |

时间是单次执行预算，不是完成保证。容量测试、长时间 soak、真实跨仓测试和生产状态核验可能需要更长时间；不得为满足预算而缩短窗口或省略证据。

## 文本检测引擎

### ECC-129 · 文本检测引擎与 Unicode 语义治理

**场景：** 新增/修改字面匹配、别名、Gap、Regex、例外、Unicode 归一化、繁简转换、匹配预算或最终审核决策。

**权威定位锚点：**
- 引擎与不可变快照：src/engine.rs
- 归一化与原文位置映射：src/normalize/base.rs、src/normalize/provenance.rs、src/normalize/t2s.rs
- 匹配器：src/matcher/literal.rs、src/matcher/alias.rs、src/matcher/gap.rs、src/matcher/regex.rs、src/matcher/exceptions.rs、src/matcher/mod.rs
- 决策与命中排序：src/policy/mod.rs
- 数据模型与 Schema：src/model.rs、schemas/
- 测试：tests/engine.rs、tests/matcher.rs、tests/matcher/literal_alias.rs、tests/matcher/gap_exceptions.rs、tests/regex_contract.rs、tests/t2s/
- Oracle 与固定 fixture：tests/oracle/、tests/fixtures/oracle/、tests/fixtures/oracle-exceptions/、tests/fixtures/oracle/unicode16/

**必须保护的语义：**
1. 一个请求中的所有 fields 必须在同一个不可变 Snapshot、revision 和 generation 上完成检测。
2. 命中位置是原始 UTF-8 文本的 byte range；归一化、大小写折叠、繁简转换和其他视图必须保留 provenance，不能返回转换后文本的偏移。
3. 字面、别名、Gap、Regex 和例外的优先级、豁免范围、证据合并、effective_action 和稳定排序必须以当前合同和测试为准。
4. 所有 fields 的候选扫描共享请求预算；取消/deadline 必须被传播，预算耗尽不能返回部分结果并伪装 scan_complete。
5. 最终 decision 必须依据完整证据计算；响应 hits 截断不得改变决策。
6. 不能将 severity 直接当作 action；effective_action 是审核决策依据。
7. 不得为提高命中率擅自扩大 Unicode 等价关系、繁简映射、空白/标点忽略或例外豁免。

**A · 新增功能 · product-capability + contract-first + tdd-workflow + test-collaboration**

~~~text
$product-capability $contract-first $tdd-workflow $test-collaboration

业务场景：imboy-textguard 文本检测引擎与 Unicode 语义治理。本次需求：[填写 matcher、normalization、policy 或规则 Schema 的新增目标]。

任务：新增指定的文本检测能力，保持已有规则包和客户端契约兼容。

先核对当前 HEAD、工作树、README、Cargo.toml、Cargo.lock、rust-toolchain.toml、schemas、src/、tests/ 和 CI。重建完整路径：请求校验 → 归一化与 provenance → base/T2S 视图 → literal/alias/gap/regex → exception filter → hit aggregation → effective_action → response ordering/truncation。

先写清输入输出和不变量，再写失败测试。新增匹配能力必须明确：
- 对原文 UTF-8 byte range 的映射规则；
- 规则、variant、scene、field、action、severity、methods 的身份和优先级；
- Unicode 归一化、大小写、全半角、不可见字符、组合字符、繁简表和 table ID；
- 例外的作用域、授权条件和可豁免的命中范围；
- candidate budget、Regex 上限、取消/deadline 和响应 hits 上限；
- 与现有规则包 Schema、semantics_id、normalization_id 和客户端字段的兼容关系。

保持单一 Snapshot、一请求共享候选预算、命中偏移映射回原文、完整证据决定 decision、错误不转 allow。不得为通过测试而放宽 oracle、扩大例外、减少预算、改变 effective_action 或生成无来源规则。不要修改历史 oracle 期望来迎合新实现；如合同本身确需改变，先提供差异和迁移方案并请求确认。

使用现有 oracle、Unicode fixture、matcher 和 engine tests 建立正反例，覆盖多字段、重复命中、繁简转换、零宽字符、组合字符、边界 byte offset、Gap、Regex、例外和预算/取消。运行 cargo fmt --all -- --check、cargo clippy --locked --all-targets -- -D warnings、cargo test --locked 和 cargo build --locked --release。只修改本次批准范围，不 commit、不 push、不合并、不部署。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 代码 · brownfield-retrospective + security-review + test-collaboration + verification-loop**

~~~text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：imboy-textguard 文本检测引擎与 Unicode 语义治理。复审范围：[填写 engine、normalization、matcher、policy 或性能热点]。

任务：由新一代 AI 模型独立复审旧 AI 生成的检测代码，识别语义漂移、错误偏移、豁免扩大、预算绕过和性能退化；对证据明确且行为保持的缺陷实施最小修复。

先核对 HEAD、工作树、Cargo.lock 和所有相关 fixture。按真实调用链独立重建输入、归一化视图、候选、例外、命中聚合、决策和响应；不要信任旧注释、测试名称或模型自评。

重点检查：
- normalization 是否改变了 byte offset，provenance 是否覆盖全角/半角、繁简、大小写、零宽字符和 Unicode 组合形式；
- literal/alias/gap/regex 的 candidate 是否都计入正确预算；
- fields 之间是否意外重置 budget，取消后是否继续扫描；
- exception 是否只豁免已授权的 rule/variant/scene/action，而没有扩大到其他命中；
- severity、effective_action、match_methods、命中排序和 MAX_RESPONSE_HITS 是否被混淆；
- Regex 编译/扫描是否受规则数和配置预算约束；
- 同一请求是否可能混用两个 revision/generation；
- 错误、预算超限、取消和未完成扫描是否被错误包装成正常 allow/scan_complete。

每项发现给出源码行号、反例输入、实际与预期输出、影响、最小修复和回归测试。性能优化先建立相同数据集、依赖锁定和环境下的基线；每次只验证一个优化假设，不得通过减少扫描、放宽语义或截断证据换取速度。

先写失败测试，再修复。涉及公共语义、Unicode 兼容、规则 Schema 或 exception 范围变化时先请求确认。运行相关测试、完整 locked CI 门禁和必要的基准对比。没有同候选基准不得声称性能提升。不 commit、不 push、不合并、不部署。
~~~

**C · 测试现有功能 / 独立验收 · test-collaboration + ai-regression-testing + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：imboy-textguard 文本检测引擎与 Unicode 语义治理。测试范围：[填写规则类型、Unicode 行为、场景或缺陷]。

任务：不先修改业务实现，独立验证现有引擎和旧 AI 生成代码。建立“检测不变量 → oracle/测试资产 → 命令 → 证据”矩阵。

先核对当前 HEAD、Cargo.lock SHA、工具链、规则 fixture、oracle manifest 和测试入口。优先使用 tests/engine.rs、tests/matcher.rs、tests/matcher/literal_alias.rs、tests/matcher/gap_exceptions.rs、tests/regex_contract.rs、tests/t2s/、tests/oracle/ 和 tests/fixtures/。明确每个 oracle 的来源、版本、hash 和适用范围，不要将 fixture 通过等同于业务语料准确率。

至少覆盖：
- 原始 UTF-8 byte offset、多个 fields、多个命中和响应截断；
- normalization、繁简转换、Unicode 组合字符、全半角、大小写和不可见字符；
- literal、alias、Gap、Regex、exception 的正反例及边界；
- exception 授权范围，不允许跨 rule/variant/scene 误豁免；
- effective_action 与 severity 分离、稳定排序和完整 decision；
- candidate budget 达上限、deadline、取消和错误路径；
- 同一请求快照 revision/generation 一致性；
- oracle 独立性，避免测试和实现共享同一个错误算法。

运行 cargo fmt --all -- --check、cargo clippy --locked --all-targets -- -D warnings、cargo test --locked、cargo build --locked --release；涉及性能时按当前基准脚本和固定环境执行，不缩短 soak 或删失败样本。

逐项报告 PASS/FAIL/BLOCKED/NOT RUN、实际命令、退出码、测试数、Cargo.lock、候选 SHA 和证据位置。没有代表性授权业务语料时，不得声称零误报或业务准确率通过。不修改业务实现、不放宽 oracle、不扩大 skip、不 commit、不 push、不合并、不部署。
~~~

## 服务运行时与协议

### ECC-130 · HTTP/gRPC 运行时、安全与容量治理

**场景：** HTTP/gRPC 协议适配、认证、请求预算、共享并发准入、取消、超时、健康检查、观测、TLS 或容量优化。

**权威定位锚点：**
- HTTP：src/api/http/
- gRPC：src/api/grpc/
- 共享 API：src/api/mod.rs
- 运行时与 Admission：src/runtime/mod.rs、src/runtime/config.rs、src/runtime/server.rs
- 指标：src/observability/
- 测试：tests/http_contract.rs、tests/grpc_contract.rs、tests/runtime_contract.rs、tests/runtime_wiring.rs、tests/runtime_process.rs、tests/observability_contract.rs、tests/final_admission_privacy.rs、tests/final_deploy_tls.rs
- 容量：benches/、tests/performance/

**必须保护的运行时边界：**
1. HTTP 和 gRPC 必须共用 transport-agnostic CheckCore 和同一套运行时准入/预算边界；不得各自实现一套业务检测逻辑。
2. 未发布有效规则时必须 NOT_READY；健康检查不能把服务存活等同于规则就绪，更不能将未就绪转成 allow。
3. 认证 scope、请求字段 presence、body size、deadline、取消、并发准入、过载和错误码必须遵守当前 HTTP/gRPC 合同。
4. 当前源码中的 WORKERS、WAITING、ADMISSION_WAIT、CHECK_BUDGET 等值是基线定位，执行时必须读取当前代码，不得把历史数值硬编码成永恒合同。
5. 客户端超时不代表底层工作已立即停止；取消后仍运行的任务不得提前释放 worker permit 或隐瞒资源占用。
6. 资源耗尽必须有界拒绝，不能无限排队或通过跳过扫描伪装成功。
7. TLS、监听地址、凭据权限、日志脱敏和生产部署加固必须分别验收；CI 本地通过不等于生产环境配置正确。\n8. 容量证据必须绑定依赖锁定：当前 Cargo.toml/Cargo.lock 曾固定 aho-corasick 1.1.5，而 docs/verification/release-manifest.json 的历史 G5 容量证据绑定 1.1.3 候选。除非有同一 1.1.5 候选的新容量证据，不得把历史 G5 PASS 继承为 1.1.5 容量 PASS。每次执行先重新核对当前依赖版本和 manifest。

**A · 新增功能 · contract-first + security-review + tdd-workflow + benchmark-optimization-loop**

~~~text
$contract-first $security-review $tdd-workflow $benchmark-optimization-loop

业务场景：imboy-textguard HTTP/gRPC 运行时、安全与容量治理。本次需求：[填写协议、认证、准入、deadline、观测或容量能力]。

任务：新增指定运行时能力，同时保持 HTTP/gRPC 的业务合同一致。

先核对当前 HEAD、Cargo.lock、README、src/api/、src/runtime/、src/observability/、proto/、tests/、benches/ 和 CI。画出 listener → transport adapter → auth/validation → shared Admission → CheckCore → immutable Snapshot 的真实调用链。

先冻结合同，再写失败测试。明确：
- HTTP/gRPC 请求字段、presence、错误码映射、认证 scope 和响应字段；
- 共享 Admission 的 worker、waiting、connection/read permits、拒绝策略和 permit 生命周期；
- 从入口开始计算的绝对 deadline，body decode、准入和 scan 是否都受同一预算约束；
- 客户端取消、断连、超时和服务关闭时，底层任务如何取消、回收和观测；
- 未发布规则、损坏配置、认证失败、过载、请求超限和内部错误的 NOT_READY/拒绝语义；
- HTTP/gRPC 是否共享同一 CheckCore、snapshot 和业务决策；
- TLS/loopback、token 文件权限、敏感字段和 metrics 暴露边界。

保持错误不转 allow、双协议共享准入和统一 deadline。不要把历史性能数字当作新版本的目标保证；每次容量优化都必须在同一候选、依赖锁定、CPU/内存和请求集下对比。

运行 HTTP/gRPC contract tests、runtime tests、privacy/TLS tests、cargo fmt/clippy/test/build。容量改动必须使用当前 performance harness 和完整冻结窗口，保留原始日志与机器资源信息。只修改批准范围，不 commit、不 push、不合并、不部署。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 代码 · brownfield-retrospective + security-review + benchmark-optimization-loop + verification-loop**

~~~text
$brownfield-retrospective $security-review $benchmark-optimization-loop $verification-loop

业务场景：imboy-textguard HTTP/gRPC 运行时、安全与容量治理。复审范围：[填写 runtime、HTTP、gRPC、Admission、TLS 或性能问题]。

任务：独立复审旧 AI 生成的运行时代码，找出双协议漂移、资源释放错误、deadline 漏洞、拒绝策略不一致和容量证据不足；允许实施有测试证明的最小修复。

先核对 HEAD、Cargo.lock、rust-toolchain、运行时配置、CI 和历史验证档案。对比 HTTP/gRPC 两条链路，检查是否真正使用共享 CheckCore、Admission 和统一 request deadline。

重点审查：
- HTTP body decode 前后是否都受总 deadline 约束；
- gRPC timeout metadata 是否符合协议、上限和全局 budget；
- 客户端取消后实际任务是否继续运行，permit 是否被提前释放；
- Admission 计数、worker/waiting 上限、连接限额、reader permit 和 overload 错误是否准确；
- HTTP status 与 gRPC status 是否按当前错误合同映射；
- 未发布规则、损坏 ACTIVE、认证失败和内部错误是否 fail-closed；
- token、body、文本、命中详情和密钥是否泄漏到日志/metrics；
- listener 是否意外绑定公网地址，TLS/证书验证是否被关闭；
- 性能测试是否绑定当前 commit、Cargo.lock、硬件资源和完整请求集。

每项发现必须有源码位置、真实反例、资源/安全影响、最小修复和回归测试。保留已有性能阈值和失败样本；不得把短测、mock 或本机结果冒充完整 soak。涉及监听地址、TLS、安全策略、默认预算或公共错误码变化时先请求确认。

先写失败测试，再实施最小修复。运行完整 locked tests、privacy/TLS tests 和相关容量测试；没有相同环境 A/B 数据时不声称性能提升。不 commit、不 push、不合并、不部署。
~~~

**C · 测试现有功能 / 独立验收 · test-collaboration + ai-regression-testing + security-review + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $security-review $verification-loop

业务场景：imboy-textguard HTTP/gRPC 运行时、安全与容量治理。测试范围：[填写 HTTP/gRPC、认证、准入、deadline、TLS 或故障场景]。

任务：不先修改业务实现，独立验证运行时和旧 AI 生成代码。建立“运行时/安全合同 → 测试资产 → 命令 → 证据”矩阵。

优先复用 tests/http_contract.rs、tests/grpc_contract.rs、tests/runtime_contract.rs、tests/runtime_wiring.rs、tests/runtime_process.rs、tests/observability_contract.rs、tests/final_admission_privacy.rs、tests/final_deploy_tls.rs。读取当前 tests/runner/commands.json 和 CI，确认测试选择器、前置服务和退出码。

至少覆盖：
- HTTP/gRPC 相同输入得到相同 decision、revision、generation 和错误语义；
- 未认证、错误 scope、字段缺失、非法 enum、坏 JSON/protobuf 和超大请求；
- 未发布规则、ACTIVE 损坏、配置缺失和启动 NOT_READY；
- 入口 deadline、body decode 延迟、gRPC timeout、客户端取消、断连和任务仍运行；
- worker/waiting/connection 上限、过载拒绝、permit 释放和服务存活；
- HTTP status/gRPC code 映射、request id 和错误 metadata；
- TLS 证书链、hostname、loopback 监听、token 权限和日志/metrics 隐私；
- 关闭服务、重启、连接中断和资源回收。

容量验证必须报告当前 HEAD、Cargo.lock SHA、工具链、CPU/内存、规则规模、请求速率、p50/p95/p99、错误/拒绝数、内存和完整时间窗口。历史 manifest 中的数字只作为历史记录，不得直接继承为当前 PASS。

运行相关 contract/runtime/privacy/TLS tests、cargo fmt/clippy/test/build。环境不具备时标 BLOCKED/NOT RUN，不得用 mock 代替真实 socket/TLS 或完整容量测试。不修改业务实现、不降低阈值、不扩大 skip、不 commit、不 push、不合并、不部署。
~~~

## 规则包发布与恢复

### ECC-131 · 规则包发布、CAS 与灾难恢复

**场景：** 规则包 Schema/校验、ACTIVE manifest、ETag/CAS、持久化、原子替换、并发发布、进程崩溃和恢复。

**权威定位锚点：**
- 发布状态机：src/rules/mod.rs
- 文件持久化与恢复：src/rules/store.rs
- 管理 HTTP API：src/api/http/manage.rs
- 测试：tests/rules_publish.rs、tests/publish_identity.rs、tests/bootstrap_table.rs、tests/fault_publish.rs、tests/fault_process.rs
- 操作证据：docs/verification/runbook.md、docs/verification/reviews/R6-recovery-grpc-smoke.md、docs/verification/reviews/R9-concurrent-cas-smoke.md

**必须保护的发布语义：**
1. ACTIVE manifest 是唯一权威活动指针；孤立 package 文件不能自动成为 ACTIVE。
2. package digest、content revision、state ETag、instance identity 和 generation 各有不同语义，不能混用。
3. 同内容重发布与陈旧 ETag 发布不同内容是不同分支；前者可能幂等成功，后者必须 CAS_CONFLICT。
4. ACTIVE manifest 损坏、package 缺失、digest 不匹配或恢复状态不可验证时必须 NOT_READY/fail-closed，不能自动回退到旧包、孤立包、默认 seed 或空包。
5. 文件 staging、fsync、rename、目录 fsync 和 history marker 是不同提交边界；rename 后 durability error 可能意味着状态未知，不能假报失败后继续写入。
6. 发布中的并发读者必须看到完整一致的 snapshot/revision/generation/digest，不能混合新旧规则。
7. 故障注入仅用于隔离测试，生产构建不得启用 fault-injection。

**A · 新增功能 · contract-first + tdd-workflow + security-review + test-collaboration**

~~~text
$contract-first $tdd-workflow $security-review $test-collaboration

业务场景：imboy-textguard 规则包发布、CAS 与灾难恢复。本次需求：[填写 Schema、发布状态机、并发 CAS、持久化或恢复能力]。

任务：新增指定规则发布能力，保护 ACTIVE 原子性和崩溃恢复语义。

先核对 HEAD、Cargo.lock、src/rules/mod.rs、src/rules/store.rs、src/api/http/manage.rs、schemas/、tests/rules_publish.rs、tests/fault_publish.rs、tests/fault_process.rs 和 docs/verification。重建完整提交边界：包体校验 → digest/revision → CAS 比较 → package staging/fsync/rename → history marker → ACTIVE manifest staging/fsync/rename → directory fsync → 内存 snapshot 切换 → 旧包清理。

先写状态机表和故障矩阵，再写失败测试。明确：
- 内容 digest、revision、state ETag、instance_id、generation 和 publisher identity；
- 当前 If-Match 与 stale ETag 的幂等/冲突规则；
- 每个文件系统操作前后失败时，旧 ACTIVE 是否保持、状态是否未知、服务是否必须 NOT_READY；
- 并发 publisher 的 single-flight/busy 行为和读者 snapshot 一致性；
- 恢复时 ACTIVE、package、digest、history marker 和 instance identity 的校验；
- orphan package、缺失 ACTIVE、损坏 manifest、目录 fsync 失败和进程强杀的处理。

不得通过扫描 packages 目录选择“看起来最新”的包；不得自动 fallback 到旧包或空包；不得把 post-rename durability unknown 当成可安全重试。保持生产构建不启用 fault-injection，故障点仅限隔离测试。

新增功能必须覆盖每个提交边界的进程/文件系统故障测试、CAS 三向、并发发布、读者一致性和重启恢复。运行 cargo test --locked 及 fault-injection 专项测试。只修改批准范围，不 commit、不 push、不合并、不部署。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 代码 · brownfield-retrospective + security-review + test-collaboration + verification-loop**

~~~text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：imboy-textguard 规则包发布、CAS 与灾难恢复。复审范围：[填写 RulesState、store、management API 或恢复路径]。

任务：独立复审旧 AI 生成的发布/恢复代码，重点找出 CAS 竞态、fsync/rename 提交语义错误、旧状态丢失和崩溃后误激活规则；对证据明确的问题实施最小修复。

先核对 HEAD、Cargo.lock、当前 release-manifest、decisions-ledger、runbook 和 R4-R9 收据。注意历史收据绑定的候选可能不是当前 main；不能直接将历史 PASS 继承到当前 HEAD。

逐步检查：
- package 是否按完整字节计算 digest，文件名是否与内容一致；
- state ETag 是否绑定 instance/generation/content revision，旧实例 ETag 是否被拒绝；
- 同内容重发、陈旧 ETag + 不同内容、非法规则包三种结果是否分开；
- staging 写入、文件 fsync、package rename、目录 fsync、history marker、manifest rename 和 root fsync 的前后故障；
- rename 后 fsync 失败是否正确标记 unknown/NOT_READY；
- ACTIVE 是否为唯一权威指针，孤立 package 是否永不自动激活；
- 并发 reader 是否只看到完整一致 snapshot；
- 发布中的旧 snapshot 回收是否有界；
- 进程重启、instance identity 改变和损坏状态是否 fail-closed；
- fault-injection feature 是否只在测试构建开启。

每个问题给出提交边界、故障注入点、前后文件状态、内存状态、API 响应、最小修复和回归证据。保留所有历史失败收据和残余，不得重写历史 manifest 来制造当前 PASS。

先新增失败测试，再实施最小修复。运行 rules_publish、publish_identity、bootstrap_table、fault_publish、fault_process 及完整 locked tests。没有重跑当前候选的证据时，不能宣称恢复或 CAS 通过。不 commit、不 push、不合并、不部署。
~~~

**C · 测试现有功能 / 独立灾难恢复验收 · test-collaboration + ai-regression-testing + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：imboy-textguard 规则包发布、CAS 与灾难恢复。测试范围：[填写发布状态机、文件系统故障点、并发或恢复场景]。

任务：不先修改业务实现，独立验证规则发布和恢复实现。建立“发布不变量 → fault-injection/test asset → 命令 → 证据”矩阵。

先核对 HEAD、Cargo.lock、当前 manifest、测试入口和历史收据的候选绑定关系。优先复用 tests/rules_publish.rs、tests/publish_identity.rs、tests/bootstrap_table.rs、tests/fault_publish.rs、tests/fault_process.rs 和 tests/support/publication.rs。

至少验证：
- 空目录 NOT_READY、合法 package 首次发布、重复相同内容幂等；
- stale ETag + 相同内容与 stale ETag + 不同内容；
- 非法 package、缺失引用、schema 错误和超大包；
- 并发 publisher、busy、读者 snapshot 一致性；
- package staging、package fsync/rename、目录 fsync、history marker、manifest staging/rename、root fsync 各故障点；
- 每个故障点后进程重启的 ACTIVE/package/history 状态；
- ACTIVE 缺失、manifest 截断、package 缺失、digest mismatch、旧 instance ETag 和 orphan package；
- post-rename durability unknown 不被误报为安全回滚；
- 生产构建不包含/不启用 fault-injection 行为。

执行 cargo test --locked --test rules_publish --test publish_identity --test bootstrap_table；再按当前 Cargo feature 和 CI 配置执行 fault-injection 专项与完整 cargo test --locked。记录每个故障点的退出码、文件状态、服务 ready 状态和原始日志。

历史 R6/R9 PASS 只能作为历史证据；当前候选必须重新绑定 HEAD、Cargo.lock、测试命令和日志。缺少 Linux 文件系统/进程强杀环境时对应项标 BLOCKED。不得修改实现、不伪造故障收据、不降低测试门禁、不 commit、不 push、不合并、不部署。
~~~

## 词库来源、质量与审核发布

### ECC-132 · 词库来源、质量与审核发布治理

**场景：** 新增、导入、更新、去重、分类或发布词库/规则包，审计数据来源、许可证、固定版本、SHA-256、质量标签和人工审核边界。

**权威定位锚点：**
- 内置候选 seed：data/dictionaries/README.md、data/dictionaries/default_review_seed.json
- 三轮来源词库：data/dictionaries/review_sources_20261020/README.md、NOTICE.md、COUNTS.json、provenance/sources.json、provenance/terms.jsonl、licenses/、rulesets/
- 来源锁：tools/lexicon/sources.lock.json
- 构建与校验：tools/lexicon/build_review_lexicon.py、tools/lexicon/validate_review_lexicon.py、tools/lexicon/test_*.py
- Schema：schemas/ruleset.schema.json
- 测试与 CI：tests/review_lexicon.rs、tests/bootstrap_table.rs、.github/workflows/review-lexicon.yml

**必须保护的数据边界：**
1. 内置 52 条 default review seed 是人工编写的候选示例，不是经验证的 40,000 条生产词库。
2. 2026-10 来源词库记录为 8,851 条复审候选；各类别数量、来源和缺口以当前 COUNTS.json/校验脚本为准，不得拼接、造词或重复计数凑目标。
3. 第三方数据必须保留各自原许可证，不能把第三方词库改称项目自身许可证。
4. 每条词必须追溯固定 source commit、Git blob、文件路径、原始行号、原词、来源标签和 SHA-256。
5. 上游词库存在不代表事实正确、合法性结论成立或业务已批准；类别标签不能直接用于认定用户或文本违法。
6. 当前来源候选全部为 medium/review、profile_field 范围，业务准确率和零误报没有被证明；不得自动提升为 block。
7. 管理 API 是全量快照替换；发布 profile-only 包前必须从权威真源导出并合并完整规则，不能覆盖现有频道/动态规则。
8. 词库构建/验证可以在维护环境联网取固定来源；生产运行和常规 CI 不得自动联网下载或自动发布规则。

**A · 新增功能 · data-provenance + security-review + contract-first + test-collaboration**

~~~text
$contract-first $security-review $contract-first $test-collaboration

业务场景：imboy-textguard 词库来源、质量与审核发布治理。本次需求：[填写新增词库、来源、类别、去重/构建能力或发布流程]。

任务：新增指定词库数据或维护工具，保持来源可追溯、许可合规和 review-only 安全边界。

先核对当前 HEAD、data/dictionaries/、tools/lexicon/、sources.lock.json、NOTICE.md、各许可证原文、COUNTS.json、provenance、ruleset Schema、Rust 测试和 review-lexicon CI。区分 default_review_seed 的人工示例与 review_sources_20261020 的第三方来源候选，不得混成同一数据质量等级。

任何新增词条/来源必须先定义来源和审核合同：
- 来源仓库、固定 commit、Git blob、文件路径、下载日期、原始文件 SHA-256 和许可；
- 原始行号、原词、来源标签、规范化键、去重算法和生成 ID namespace；
- 过滤/分类规则、排除原因、变换步骤和可重建命令；
- candidate/review/shadow/approved/block 等状态与业务批准责任；
- 目标场景、action、severity、误报评估和回滚方案。

必须使用真实来源记录，不得合成词、拼接变体、重复计数、补造来源或为达到数量目标降低质量。第三方许可证必须原样保留并逐来源核验；项目许可证不覆盖第三方数据。来源标签不等于事实判断或法律结论。

新增规则默认保持 review/shadow；没有代表性业务标注语料和明确业务授权，不得启用新的 block。发布前验证完整规则包、scene、severity、action、normalization_id、t2s_table_id、Schema 和稳定 ID。管理 API 是全量快照替换，不能把 profile-only 包直接覆盖现有 channel/moment 规则；必须先从权威真源导出完整包、合并、去重、验证和审核。

运行 Python 单测、validate_review_lexicon.py、Rust review_lexicon/bootstrap_table 测试和 fault-injection 回归。CI 不应自动联网采集来源或自动激活新词库。只修改本次批准的数据/工具，不 commit、不 push、不合并、不发布规则。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 数据代码 · brownfield-retrospective + security-review + test-collaboration + verification-loop**

~~~text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：imboy-textguard 词库来源、质量与审核发布治理。复审范围：[填写词库数据集、来源锁、构建器、校验器或发布包]。

任务：独立复审旧 AI 生成的数据/脚本/分类结果，识别来源失真、许可遗漏、重复计数、生成词伪装成来源词、分类越界和全量替换风险。

先核对 HEAD、当前 data/ 文件、sources.lock、provenance、licenses、NOTICE、COUNTS、构建器、校验器、Schema、Rust tests 和 CI。按每个词条追溯：词条 ID → normalized key → 原始词 → source id → commit/blob/path/line → SHA-256 → license → transform/filter decision → category/action/severity/scene。

重点审查：
- source commit/blob 是否固定且与实际内容匹配；
- 来源文件是否完整读取，是否误将转载来源算作独立事实确认；
- 去重是否在规范化键上稳定执行，是否有重复/变体拼接凑数量；
- 词条 ID 是否跨旧版本稳定或明确标记为新 namespace；
- category 是否过度推断，是否把政治观点、人物、新闻、教育或普通讨论错误当成违规；
- 第三方 license/NOTICE 是否完整，是否错误套用项目许可证；
- business_validation 是否被错误标为通过；
- severity/action/scene 是否被 AI 擅自提升；
- profile-only 包是否可能覆盖完整 ACTIVE 规则；
- seed bootstrap、ACTIVE 持久状态和损坏恢复是否被数据更新绕过。

每项发现给出具体词条/文件/行号、来源链、许可、规范化冲突、风险和最小修复。保留缺口，不为达到 10,000/类别目标合成或重复计数。没有人工业务语料和审核授权时，不得声称准确率、零误报或 block 生产可用。

先运行离线校验和现有测试，再修复数据/脚本问题。来源新增必须固定版本和摘要；生产运行不联网拉取来源，CI 不自动更新 ACTIVE。涉及类别政策、审核状态或 block 启用必须请求业务批准。不 commit、不 push、不合并、不发布规则。
~~~

**C · 测试现有功能 / 独立数据审计 · test-collaboration + ai-regression-testing + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：imboy-textguard 词库来源、质量与审核发布治理。测试范围：[填写来源集、某一类别、构建/校验脚本或规则包]。

任务：不先修改数据或业务实现，独立验证词库的来源、许可、质量、Schema 和审核动作。建立“数据质量不变量 → 文件/脚本/测试 → 命令 → 证据”矩阵。

先核对 HEAD、sources.lock、provenance/sources.json、provenance/terms.jsonl、NOTICE、licenses、COUNTS、各 ruleset、default_review_seed 和 CI workflow。不要仅凭 README 数字判定；实际运行离线校验。

至少验证：
- 每个 source id 都能映射固定 repo/ref/blob/path/license/sha256；
- commit/blob/hash 格式正确，文件摘要与原始内容一致；
- 每条 term 有原始 source line、原词、规范化键、稳定 ID 和来源；
- 去重后没有重复 normalized key、伪造扩展、合成词或重复计数；
- 类别计数与 COUNTS、每轮新增量、总数严格一致；
- 第三方许可文件完整，NOTICE 与来源锁一致；
- default 52 条 seed 与 8,851 条来源候选严格区分；
- 来源候选当前的 medium/review/profile_field 边界没有被意外改变；
- 不把 review 解释成自动拦截，不把 source tag 解释成法律结论；
- 完整包与单类别包均符合 Schema；
- 测试不下载外部数据、不自动发布规则、不替换 ACTIVE。

运行 python3 -m unittest discover -s tools/lexicon -p 'test_*.py' -v、python3 tools/lexicon/validate_review_lexicon.py、cargo test --locked --test review_lexicon --test bootstrap_table，以及当前 CI 中对应 fault-injection tests。记录真实命令、退出码、数量、来源 hash 和证据位置。

没有人工标注语料时，业务准确率、召回率和零误报必须标 NOT MEASURED。没有许可证审查或业务授权时，不得判定数据可生产启用。不修改数据、不补造词、不改审核动作、不降低质量门禁、不 commit、不 push、不合并、不发布规则。
~~~

## IMBoy 消费端集成、部署与回滚

### ECC-133 · IMBoy 消费端集成、部署切流与回滚治理

**场景：** TextGuard 与 IMBoy Backend 的跨仓协议/业务集成、legacy/shadow/rust 模式、规则发布者、业务审核结果、部署升级、切流和回滚。

**权威定位锚点：**
- TextGuard 协议：proto/、src/api/、src/runtime/
- TextGuard 部署与人工验收：docs/operations/deploy-binary-prod.md、docs/operations/verify-production.md
- TextGuard 历史验证：docs/verification/README.md、release-manifest.json、decisions-ledger.md、runbook.md、reviews/
- Backend 消费端当前定位：imboy 仓 src/moderation/moderation_business.erl、moderation_shadow.erl、moderation_detector_transport.erl、moderation_detector_http.erl、moderation_detector_grpc.erl、moderation_detector_grpcbox.erl、src/logic/user_logic.erl、src/moderation/textguard_publisher.erl
- Backend 相关测试：test/lib/textguard_business_tests.erl、textguard_shadow_tests.erl、textguard_contract_tests.erl、textguard_integration_tests.erl、textguard_publisher_tests.erl、moderation_detector_transport_tests.erl
- Backend 迁移/验证入口：priv/migrations/00000197_textguard_review_metadata.*、scripts/verify_textguard_*.py（执行前重新核对当前文件）

**必须保护的跨仓边界：**
1. TextGuard 是检测服务；Backend 仍负责业务授权、订单/内容上下文、复核队列、数据持久化和业务最终处理。检测命中不是自动入账、封号或内容删除。
2. legacy、shadow、rust 的真实行为必须从当前 Backend 代码确认；配置写入、运行时 ETS 状态和 release sys.config 持久化是不同层次。
3. availability_compat 只对当前代码定义的 facility failures（如 overloaded、not_ready、connection_failed、timeout）走兼容降级；其他检测错误可能 fail-closed。必须按当前实现和调用方处理结果核实，不能笼统写成“任何错误都放行”。
4. 当前 Backend 有 channel_message、moment_post、profile_field 等业务入口；但服务能力、测试覆盖、当前规则包适用场景和实际生产切流范围不是同一件事。必须逐个确认可见性、加密、字段 allowlist、数据集 scene 和当前运行配置。
5. 当前生产手册中的 profile-only 切流描述，不能覆盖或替代 Backend 当前代码中其他 scene 的实现事实；同样，源码/测试存在也不能证明这些 scene 已在生产启用。
6. medium/low review 与 high/block 的业务结果、保存/入队/拒绝、content_version 和并发更新保护必须以当前 Backend 真实代码为准。
7. TextGuard 发布 API 是全量快照替换；Backend PostgreSQL publisher 若为规则权威真源，手工发布包可能被周期同步覆盖。发布前必须确认唯一真源和完整包合并顺序。
8. 历史 release-manifest 是时间点快照。2026-10-20 manifest 中 G9 NOT_AUTHORIZED 之后，decisions-ledger 记录了用户授权的二进制生产部署；不能继续把旧 G9 当作当前状态，也不能仅凭部署手册中的期望输出宣称当前业务已切流。
9. 任何生产 SSH、读取生产凭据、发布规则、切换 rust、重启服务、修改 sys.config 或业务切流都需要用户对该具体生产操作另行明确授权。本案例默认只读审计与隔离环境验证。

**A · 新增功能 · contract-first + security-review + test-collaboration + verification-loop**

~~~text
$contract-first $security-review $test-collaboration $verification-loop

业务场景：imboy-textguard 与 IMBoy Backend 消费端集成、部署切流与回滚。本次需求：[填写新增协议、业务场景、发布、部署或回滚能力]。

任务：设计并实施指定的跨仓集成能力；先完成能力盘点和跨仓契约，再决定哪些仓库需要改动。

先分别核对 TextGuard 与 Backend 的当前 HEAD、分支、工作树和 WIP。TextGuard 侧阅读 README、proto、src/api、src/runtime、docs/operations 和 docs/verification；Backend 侧阅读 AGENTS/CLAUDE（若存在）、moderation_business、moderation_shadow、moderation_detector_transport、HTTP/gRPC adapter、publisher、user_logic 和对应测试。不要只根据历史手册推断当前实现。

先建立跨仓矩阵：
- Backend 业务入口/scene/field → 是否调用 TextGuard；
- HTTP/gRPC 协议字段、enum、错误码、deadline、request id 和响应验证；
- legacy/shadow/rust 的业务语义与切换状态；
- TextGuard 规则包来源、publisher、完整快照和 ACTIVE generation；
- allow/review/block/unchecked_degraded 的保存、复核队列、拒绝和日志行为；
- private channel/private moment/E2EE payload 的排除与权限边界；
- 生产二进制、systemd、secret 权限、loopback、升级和回滚方式。

明确区分：服务支持的 scene、Backend 代码实现的 scene、自动化测试覆盖的 scene、当前规则包包含的 scene、当前生产启用的 scene。它们必须逐项有证据，不能互相推导。

availability_compat 的行为必须按当前 Backend failure/调用代码逐个错误类别验证，不能笼统描述为所有错误 fail-open。核对 mode 切换后 ETS/application env 与 sys.config 的持久化差异；检查新 release 是否继承配置。规则发布前确认唯一权威 publisher，管理 API 全量替换时必须合并完整规则包。

先写跨仓 contract tests 和隔离集成测试，再实施最小差异。TextGuard 仓只修改服务侧批准文件；需要修改 Backend 时先明确列出 Backend 文件和独立 PR 范围，不得在 TextGuard 分支中假装完成消费端改动。默认不连接生产、不发布真实规则、不切换业务、不触碰真实用户数据。

运行 TextGuard locked CI、Backend 相关 EUnit/契约/集成测试和双协议闭环测试。报告两个仓的 commit、测试命令、退出码、协议版本、规则包 digest、generation 和证据位置。任何生产切流/部署另行请求明确授权。不 commit、不 push、不合并、不部署。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 跨仓代码 · brownfield-retrospective + security-review + test-collaboration + verification-loop**

~~~text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：imboy-textguard 与 IMBoy Backend 消费端集成、部署切流与回滚。复审范围：[填写 transport、moderation_business、shadow、publisher、profile/channel/moment 业务路径或部署文档]。

任务：由新一代 AI 模型独立复审跨仓旧 AI 代码，识别协议漂移、业务审核结果错误、模式切换竞态、规则覆盖、部署配置丢失和回滚缺陷；对证据明确的问题实施最小修复。

先核对两个仓库的当前 HEAD、工作树、分支、测试和部署文档。对照 TextGuard proto/HTTP schema 与 Backend moderation_detector_transport、HTTP/gRPC adapter；核对 Backend 当前业务调用链和测试 fixture。不要把历史候选 commit、旧 manifest 或操作手册示例当成当前代码证明。

重点审查：
- HTTP/gRPC 是否共用相同业务语义、字段校验、错误分类和 deadline；
- scene 是否被映射错误，profile/channel/moment 的真实调用入口和权限边界是否一致；
- private channel/private moment、E2EE/ciphertext 和不可确认可见性的行为；
- legacy、shadow、rust 模式是否在业务代码、ETS、application env 和 sys.config 一致；
- shadow 队列、过期样本、取消、模式切换和隐私保护；
- availability_compat 对 overloaded/not_ready/connection_failed/timeout 与其他错误的区别；
- block/review/allow/unchecked_degraded 如何影响保存、复核队列、content_version 和并发更新；
- 规则包是否由唯一权威 publisher 管理，手工发布是否可能被 PostgreSQL 同步覆盖；
- 全量快照替换是否保留旧 scene、规则 ID、action、regex 和 exception；
- 生产部署文档中的地址、目录、generation、规则数和当前实际部署是否已过期；
- 热切换是否只修改运行时状态，release 重启/蓝绿发布是否丢失 sys.config 配置；
- 回滚是否能快速恢复 legacy，并保留可审计的运行模式和错误计数。

特别处理历史证据时序：release-manifest 2026-10-20 的 G9 NOT_AUTHORIZED 是当时快照；decisions-ledger 后续记录了用户授权的二进制生产部署。必须将旧 manifest 与后续部署收据分开，重新核实当前服务版本、规则 generation、Backend mode 和切流状态。文档中的期望输出不是执行收据。

每项发现提供仓库/文件/行号、跨仓调用链、风险、最小修复、回归测试和证据绑定。涉及生产状态只读核验也不得访问生产服务器，除非用户另行授权。行为保持型修复先写失败测试；公共业务范围、failure_policy、审核动作、publisher 真源或生产配置变化先请求确认。

运行两个仓库的相关测试、HTTP/gRPC 闭环和部署文档静态检查。生产部署、发布、切流和回滚一律不执行。不 commit、不 push、不合并、不部署。
~~~

**C · 测试现有功能 / 独立跨仓验收 · test-collaboration + ai-regression-testing + security-review + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $security-review $verification-loop

业务场景：imboy-textguard 与 IMBoy Backend 消费端集成、部署切流与回滚。测试范围：[填写 scene、transport、业务保存/复核、publisher 或部署/恢复切片]。

任务：不先修改业务实现，独立验证跨仓合同和旧 AI 生成实现。建立“业务不变量 → 两仓代码/测试 → 命令 → 证据”矩阵。

先核对两个仓库当前 HEAD、工作树、proto/HTTP schema、Backend adapter、业务入口、publisher、迁移和测试。优先复用 TextGuard tests/http_contract.rs、grpc_contract.rs、runtime_wiring.rs、final_admission_privacy.rs、final_deploy_tls.rs；Backend test/lib/textguard_business_tests.erl、textguard_shadow_tests.erl、textguard_contract_tests.erl、textguard_integration_tests.erl、textguard_publisher_tests.erl、moderation_detector_transport_tests.erl。

至少验证：
- HTTP 与 gRPC 相同输入、相同 snapshot 下 decision/hits/revision/generation 一致；
- legacy 不调用 TextGuard，shadow 不改变 legacy 业务结果，rust 才按当前合同生效；
- channel_message、moment_post、profile_field 的代码入口、field allowlist、私有内容排除和 E2EE 排除；
- review 保存+入队、block 拒绝、allow 正常保存、unchecked_degraded 降级路径；
- failure_policy 对设施错误和协议/业务错误的不同处理；
- shadow 样本队列容量、TTL、模式切换、取消和隐私；
- content_version 绑定、并发资料更新、复核记录与实际保存值一致；
- publisher 的 If-Match、完整快照、source of truth、规则合并和 ACTIVE generation；
- TextGuard 未就绪、服务断开、HTTP/gRPC 超时、过载和损坏规则包；
- 部署配置是否持久化、重启是否回到预期 mode、蓝绿 release 是否丢配置；
- legacy 回退路径和规则回滚的独立性。

当前业务手册描述的 profile-only 切流范围、Backend 源码中的多个 scene、测试覆盖和生产当前状态必须分别列出；发现不一致时标 OPEN，不要自行推断哪个已生产启用。

生产状态核验不得连接生产服务器、读取 secret 或执行任何生产写入。使用隔离数据库、测试凭据、mock service 或测试容器验证；真实生产部署/切流证据缺失时标 BLOCKED/NOT RUN。历史 manifest PASS 不得继承为当前候选 PASS。

运行两个仓库对应的 locked CI/EUnit、双协议真实闭环和相关集成测试，记录各自 commit、命令、退出码、测试数、规则包 digest/generation 和日志位置。不修改业务实现、不降低门禁、不扩大 skip、不伪造生产证据、不 commit、不 push、不合并、不部署。
~~~

## 维护说明

- 本文件只维护 imboy-textguard 的 ECC-129～133；全局编号和跨仓入口由 Backend 主仓统一索引维护。
- docs/verification 是实际验收证据和历史决策真源；ECC 只指导 AI 如何使用和更新这些证据，不创建重复的验收档案。
- release-manifest、decisions-ledger、runbook 和生产操作手册必须按时间和候选指纹阅读；后续事件不得覆盖历史快照，历史 PASS 不得自动继承。
- 词库数据质量、生产服务健康、Backend 业务切流是三个独立验收维度，不能互相替代。
