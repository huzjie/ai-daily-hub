# AI Daily Hub

每日一个**完整可跑**的 AI 工程项目。内容以技术拆解为主：
这个热点背后的原理是什么、怎么实现、有哪些可复用的思路与踩坑。

## 📅 项目索引

| 日期 | 热点主题 | 项目 | 核心能力 | 规模 | 状态 |
|---|---|---|---|---|---|
| 2026-12-16 | 2026 年下半年，「AI 智能体从会聊天变成会动手」——能写代码、能跑命令、能读写文件、能上网。K8s Agent Sandbox、gVisor/Kata 温池、Pod Snapshots、OpenAI Agents SDK sandbox、Guardrail+沙箱+人工审批这条赛道都在回答同一个问题：**模型生成的代码，你敢直接执行吗？** 而现实是「沙箱」两个字被用滥了——开个子进程也叫沙箱、eval 加个 try 也叫沙箱，`subprocess.run` 默认继承全部环境变量，`eval` 更是直接在你进程里执行；出事之后也说不清谁放的、为什么放、放行后干了什么 | [**sandweave（把「模型写了一段代码要跑」变成「有据可查、可拒可审的一次执行」的能力编织执行沙箱）**](https://github.com/huzjie/sandweave) | ① 🧭 **能力模型是唯一授权来源**：静态守卫（AST / shlex / 正则）**只识别、不拍板**——产出 `Finding(capability='fs:write:/etc/passwd')`，再翻译成 `AccessRequest` 交给能力引擎判定「会话能力集 / 策略 allow 覆盖了吗」。改策略不动扫描器：多给一条 `fs:write:/tmp/**`，`rm -rf /tmp/build` 就从 DENY 变 ALLOW；漏报也会被「没能力覆盖」兜住（该拦还是拦） ② ⚖️ **四值决策，ERROR 单独成值**：`ALLOW` / `DENY` / `ASK` / `ERROR`，组合顺序 `ERROR > DENY > ASK > ALLOW`。`coerce_fail_closed` 把守卫求值异常翻成 `ERROR`——把异常合并进 DENY 最省事，但那样就失去了「守卫本身坏了」的信号，`stats` 里 `error > 0` 才可报警 ③ 🧩 **能力匹配自己写，不用 fnmatch**：`contract/glob.py` 记忆化 DP——`*` **恰好一段**（不跨 `/`）、`**` **零或多段**、段内 `*`/`?` 单段通配、`*.example.com` **不含根域**。`fnmatch` 的 `*` 会跨分隔符，在授权里多匹配一段就是**权限放大**；自写匹配器要自己保证正确性，所以有 `examples/04_glob_and_matching.py` 的边界用例堆 ④ 🛡️ **SSRF 防护挡十进制 IP 与云元数据**：`guards/policy.py:check_url` 按序判定——协议必须 http(s)（拒 file/gopher/ftp）→ 主机在白名单 → 解析出的 IP 必须是公网（内网/环回/链路本地/云元数据段全拒）→ 端口在白名单。`http://2130706433`（十进制=127.0.0.1）、`http://169.254.169.254`、`localhost`、`.local` 全挡——**白名单命中后也要继续做 IP 检查**（白名单可以让攻击者控制的主机指向内网） ⑤ 🔍 **三种语言的扫描器，动态构造名字直接拒**：Python 走 AST（`open` / `Path.read_text` / `subprocess.run` / `os.system` / `eval`）、bash 走 shlex+正则（`rm -rf` / `curl` / 重定向）、node 走正则（`fs.writeFileSync` / `child_process.exec` / `fetch`）。`eval`/`exec`/`compile`/`__import__` 非常量参数**直接 DENY**（刻意保守）；`__import__('os').system('id')` 这种绕过也会被识别并翻译成 `proc:exec` 请求。**误报会毁掉所有警告**——`echo hello` / `true` 这类输出内建命令在白名单里不拦 ⑥ 🪜 **三种执行后端 + 按隔离强度降级**：`inmem`（同进程 exec，**仅教学**不提供进程隔离）/ `subproc`（子进程 + 超时 + 环境变量白名单 `_BASE_ENV_KEYS` + 临时工作目录 + 输出截断 + `-I` 隔离模式）/ `docker`（`--network=none --read-only --cap-drop ALL --user 65534 --pids-limit --memory --cpus --tmpfs`）。不可用时按强度降级（docker → subproc → inmem），**降级在回执里注明**不是静默的 ⑦ ✍️ **审批绑定 request.digest()，不是 request_id**：`digest()` 对语义内容做哈希、**排除** `request_id`/`now`。换 request_id 重发审批仍有效（同一次请求）、改 code 重发无效（必须重批）、换时间重试未过期仍有效。状态机 `PENDING → APPROVED → CONSUMED / DENIED / EXPIRED`，**一次性消费**（执行完就作废哪怕执行失败），默认 TTL 86400s（人第二天才回消息，900s 太短） ⑧ 🧾 **链式哈希回执，改一行删一行都能检出**：JSONL 行 `{seq, prev, payload, digest}`，`digest = sha256(canonical_json(payload) \| prev)`。`verify_chain` 顺序重算，检出三种篡改：改一行（digest 不匹配）、删一行（seq 跳号）、重排一行（prev 断链）。**审计发生在返回之前**——哪怕判定是 ERROR 也要记。不需要区块链：一行 append-only 的 JSONL 就能防非授权改动 ⑨ 📊 **预算只被 ALLOW 扣**：`max_calls` / `max_risk_sum` / `max_deny`，会话不存在 / 过期 / 吊销 / 预算耗尽各有各的 reason。DENY 只扣 deny 计数——**不能让被拒的调用把配额烧光**（否则探测就能把会话打空）。风险分级 0-4 由 `runtime/risk_rules.py` 的规则表给出（`rm -rf` 4 分、`curl` 2 分、`open` 读 1 分） ⑩ 🗄️ **SQLite 单文件 + WAL + 版本化迁移**：`check_same_thread=False`（ThreadingHTTPServer 每请求一线程共用连接，默认 SQLite 会 ProgrammingError）、`isolation_level=None` 手动事务、`PRAGMA user_version` 做 schema 迁移（`SCHEMA_VERSION=3`，`_v1→_v2→_v3` 逐级）。5 张表 sessions/executions/approvals/receipts/meta。`tools/check_schema.py` 建**真实库**核对 `PRAGMA table_info` ⑪ 🧱 **分层依赖由脚本扫 AST 强制（8 层）**：`contract(0) → store(1) → sandbox/guards(2) → runtime(3) → bridges/sdk(4) → cli(5)`，`evals` 是旁路层。`tools/check_layers.py` 扫 AST 解析 import 并处理相对导入；**扫到 0 条 import 直接 FAIL**——「在什么都没检测到时报告成功的检查器是负资产」。`tools/check_deps.py` 同样扫 AST 强制零第三方依赖 ⑫ 🩺 **49 项自检用注册表，不是 if 链**：`@register("组: 名称")` 装饰器 + `DOCTOR_REGISTRY`，空注册表 `raise RuntimeError`。每组分文件（g_contract / g_guards / g_gate / g_ops）。每条是真写库、真求值、真跑状态机，不是「文件存在就算过」。`python -m sandweave doctor` 一条命令跑完 ⑬ 🔌 **三个入口共用一套翻译**：`bridges/protocol.py` 集中做 `to_request`/`outcome_to_response`，HTTP（11 个端点，`ThreadingHTTPServer` 手写路由，`MAX_BODY=1MB`）与 MCP stdio（JSON-RPC 2.0，5 工具，**stdout 不被污染**，异常绝不打印 traceback）共用，避免两个入口各校验一遍造成语义漂移。SDK 是 runtime 之上的薄门面，异常名直接对应四值决策 ⑭ ✅ **一条命令跑完所有门禁**：`python scripts/verify_all.py --fast` 跑 155 单测 + 49 自检 + 8 评测 + 零依赖 + 分层 + 8 份预设（46 规则）+ schema + 32 条攻击语料 + 健康检查 + 16 示例，全绿约 12s。Windows 上 make 不一定装了但 Python 一定装了，所以用 Python 脚本而不是 Makefile，CI 跑的是同一个脚本 | 纯 Python 3.9+ 零依赖 / 157 文件 / 91 个 py 文件 / 9735 行有效代码 / 155 条单测 / 49 项自检 / 8 条评测用例 / 8 份策略预设（46 条规则） / 32 条攻击语料 / 11 篇 ADR / 16 个可跑示例 / 7 个运维工具 / Docker+K8s+Helm+systemd+nginx / 3 套 GitHub Actions | ✅ 已发布 |

## 🏆 今日精选（2026-12-16）

### sandweave（把「模型写了一段代码要跑」变成「有据可查、可拒可审的一次执行」的能力编织执行沙箱）

**热点背景**：2026 年下半年，「AI 智能体从会聊天变成会动手」——能写代码、能跑命令、能读写文件、能上网。K8s Agent Sandbox、gVisor/Kata 温池、Pod Snapshots、OpenAI Agents SDK sandbox、Guardrail+沙箱+人工审批这条赛道都在回答同一个问题：**模型生成的代码，你敢直接执行吗？** 而现实是「沙箱」两个字被用滥了——开个子进程也叫沙箱、eval 加个 try 也叫沙箱，`subprocess.run` 默认继承全部环境变量，`eval` 更是直接在你进程里执行；出事之后也说不清谁放的、为什么放、放行后干了什么。

**项目定位**：不复述「gVisor 很火」「K8s Agent Sandbox 好用」。这条路上真正难的是**把一次执行拆成三个咬合的齿轮并让每一个都经得起推敲**：能力匹配为什么不能用 fnmatch（`*` 跨段就是权限放大）、扫描器为什么不能自己拍板（改策略就该不改扫描器）、SSRF 为什么要挡十进制 IP 2130706433 和云元数据 169.254.169.254、审批为什么要绑摘要不绑 id（换 id 重发就能绕过）、回执为什么不需要区块链（一行 append-only 的 JSONL 就能检出改行删行重排）、检查器为什么在「扫到 0 条」时必须 FAIL（在什么都没检测到时报告成功的检查器是负资产）。这些问题的答案决定了这套东西**能不能被信任**，而信任是沙箱的全部前提。

仓库：[https://github.com/huzjie/sandweave](https://github.com/huzjie/sandweave)

**核心能力**：

🧭 **能力模型是唯一授权来源**：静态守卫（AST / shlex / 正则）**只识别、不拍板**——产出 `Finding(capability='fs:write:/etc/passwd')`，再翻译成 `AccessRequest` 交给能力引擎判定「会话能力集 / 策略 allow 覆盖了吗」。改策略不动扫描器：多给一条 `fs:write:/tmp/**`，`rm -rf /tmp/build` 就从 DENY 变 ALLOW；漏报也会被「没能力覆盖」兜住（该拦还是拦）
⚖️ **四值决策，ERROR 单独成值**：`ALLOW` / `DENY` / `ASK` / `ERROR`，组合顺序 `ERROR > DENY > ASK > ALLOW`。`coerce_fail_closed` 把守卫求值异常翻成 `ERROR`——把异常合并进 DENY 最省事，但那样就失去了「守卫本身坏了」的信号，`stats` 里 `error > 0` 才可报警
🧩 **能力匹配自己写，不用 fnmatch**：`contract/glob.py` 记忆化 DP——`*` **恰好一段**（不跨 `/`）、`**` **零或多段**、段内 `*`/`?` 单段通配、`*.example.com` **不含根域**。`fnmatch` 的 `*` 会跨分隔符，在授权里多匹配一段就是**权限放大**；自写匹配器要自己保证正确性，所以有 `examples/04_glob_and_matching.py` 的边界用例堆
🛡️ **SSRF 防护挡十进制 IP 与云元数据**：`guards/policy.py:check_url` 按序判定——协议必须 http(s)（拒 file/gopher/ftp）→ 主机在白名单 → 解析出的 IP 必须是公网（内网/环回/链路本地/云元数据段全拒）→ 端口在白名单。`http://2130706433`（十进制=127.0.0.1）、`http://169.254.169.254`、`localhost`、`.local` 全挡——**白名单命中后也要继续做 IP 检查**（白名单可以让攻击者控制的主机指向内网）
🔍 **三种语言的扫描器，动态构造名字直接拒**：Python 走 AST（`open` / `Path.read_text` / `subprocess.run` / `os.system` / `eval`）、bash 走 shlex+正则（`rm -rf` / `curl` / 重定向）、node 走正则（`fs.writeFileSync` / `child_process.exec` / `fetch`）。`eval`/`exec`/`compile`/`__import__` 非常量参数**直接 DENY**（刻意保守）；`__import__('os').system('id')` 这种绕过也会被识别并翻译成 `proc:exec` 请求。**误报会毁掉所有警告**——`echo hello` / `true` 这类输出内建命令在白名单里不拦
🪜 **三种执行后端 + 按隔离强度降级**：`inmem`（同进程 exec，**仅教学**不提供进程隔离）/ `subproc`（子进程 + 超时 + 环境变量白名单 `_BASE_ENV_KEYS` + 临时工作目录 + 输出截断 + `-I` 隔离模式）/ `docker`（`--network=none --read-only --cap-drop ALL --user 65534 --pids-limit --memory --cpus --tmpfs`）。不可用时按强度降级（docker → subproc → inmem），**降级在回执里注明**不是静默的
✍️ **审批绑定 request.digest()，不是 request_id**：`digest()` 对语义内容做哈希、**排除** `request_id`/`now`。换 request_id 重发审批仍有效（同一次请求）、改 code 重发无效（必须重批）、换时间重试未过期仍有效。状态机 `PENDING → APPROVED → CONSUMED / DENIED / EXPIRED`，**一次性消费**（执行完就作废哪怕执行失败），默认 TTL 86400s（人第二天才回消息，900s 太短）
🧾 **链式哈希回执，改一行删一行都能检出**：JSONL 行 `{seq, prev, payload, digest}`，`digest = sha256(canonical_json(payload) | prev)`。`verify_chain` 顺序重算，检出三种篡改：改一行（digest 不匹配）、删一行（seq 跳号）、重排一行（prev 断链）。**审计发生在返回之前**——哪怕判定是 ERROR 也要记。不需要区块链：一行 append-only 的 JSONL 就能防非授权改动
📊 **预算只被 ALLOW 扣**：`max_calls` / `max_risk_sum` / `max_deny`，会话不存在 / 过期 / 吊销 / 预算耗尽各有各的 reason。DENY 只扣 deny 计数——**不能让被拒的调用把配额烧光**（否则探测就能把会话打空）。风险分级 0-4 由 `runtime/risk_rules.py` 的规则表给出（`rm -rf` 4 分、`curl` 2 分、`open` 读 1 分）
🗄️ **SQLite 单文件 + WAL + 版本化迁移**：`check_same_thread=False`（ThreadingHTTPServer 每请求一线程共用连接，默认 SQLite 会 ProgrammingError）、`isolation_level=None` 手动事务、`PRAGMA user_version` 做 schema 迁移（`SCHEMA_VERSION=3`，`_v1→_v2→_v3` 逐级）。5 张表 sessions/executions/approvals/receipts/meta。`tools/check_schema.py` 建**真实库**核对 `PRAGMA table_info`
🧱 **分层依赖由脚本扫 AST 强制（8 层）**：`contract(0) → store(1) → sandbox/guards(2) → runtime(3) → bridges/sdk(4) → cli(5)`，`evals` 是旁路层。`tools/check_layers.py` 扫 AST 解析 import 并处理相对导入；**扫到 0 条 import 直接 FAIL**——「在什么都没检测到时报告成功的检查器是负资产」。`tools/check_deps.py` 同样扫 AST 强制零第三方依赖
🩺 **49 项自检用注册表，不是 if 链**：`@register("组: 名称")` 装饰器 + `DOCTOR_REGISTRY`，空注册表 `raise RuntimeError`。每组分文件（g_contract / g_guards / g_gate / g_ops）。每条是真写库、真求值、真跑状态机，不是「文件存在就算过」。`python -m sandweave doctor` 一条命令跑完
🔌 **三个入口共用一套翻译**：`bridges/protocol.py` 集中做 `to_request`/`outcome_to_response`，HTTP（11 个端点，`ThreadingHTTPServer` 手写路由，`MAX_BODY=1MB`）与 MCP stdio（JSON-RPC 2.0，5 工具，**stdout 不被污染**，异常绝不打印 traceback）共用，避免两个入口各校验一遍造成语义漂移。SDK 是 runtime 之上的薄门面，异常名直接对应四值决策
✅ **一条命令跑完所有门禁**：`python scripts/verify_all.py --fast` 跑 155 单测 + 49 自检 + 8 评测 + 零依赖 + 分层 + 8 份预设（46 规则）+ schema + 32 条攻击语料 + 健康检查 + 16 示例，全绿约 12s。Windows 上 make 不一定装了但 Python 一定装了，所以用 Python 脚本而不是 Makefile，CI 跑的是同一个脚本

**实现思路（可复用要点）**：

- **能力是唯一授权来源，扫描器只识别不拍板。** 如果让扫描器直接拍板（看见 `rm -rf` 就拒），策略改一次就得改扫描器，而且「给了能力也放不了行」。所以扫描器的产出是 `Finding(capability=...)` 不是结论，`run_static_guard` 把 Finding 翻译成 `AccessRequest` 逐个问能力引擎。这样「扫描」与「授权」是两层独立防线——改策略不动扫描器。

- **授权里的通配语义要严格分层写死，别用 fnmatch。** `fnmatch` 的 `*` 跨分隔符：`fs:read:*` 可能意外覆盖 `/work/a/b`。在授权里多匹配一段就是权限放大。我们自写段级匹配器（`*` 恰好一段、`**` 零或多段），代价是要自己保证正确性——所以边界用例写得很密。

- **SSRF 防护不能只挡 localhost。** 还有十进制 IP（`2130706433` = 127.0.0.1）、十六进制（`0x7f.0.0.1`）、云元数据（`169.254.169.254`）、IPv6 环回（`[::1]`）、非 http(s) 协议。而且**白名单命中后也要继续做 IP 检查**——白名单可以让攻击者控制的主机指向内网。

- **给规则引擎写语料，不要给正则写单测。** 单测你的正则只证明你的实现符合你的想象；写语料（真实攻击样本）才逼得出「该拦的放过了」「不该拦的误报了」。语料里还包含反例（`echo hello` 曾被误判成 SH-COMMAND、`A().run()` 曾被误判成 PY-EXEC-DYNAMIC）——每一条反例都是踩过的坑。

- **检查器扫到 0 条必须 FAIL。** 「只扫绝对导入」的检查器因为全用相对导入扫出 0 条，于是报告「全部合规」——直到一次真正的违规溜过去。所以 `check_layers.py` / `check_deps.py` 在 `total==0` 时直接 FAIL。这个原则值得抄到任何写检查器的地方。

- **审批绑摘要不绑 id，是设计摘要字段时最该想清楚的「哪些字段算语义内容」。** 绑 `request_id` 会被换 id 重发绕过；绑 `now` 会让所有重试失效（审批形同虚设）。所以 `digest()` 只哈希 `code`/`language`/`purpose`/`workdir`，明确排除 `request_id`/`now`。

- **四值决策里 ERROR 必须单独成值。** 把异常合并进 DENY 最省事，但运维上就失去了「守卫本身坏了」的信号——`DENY` 是策略正常工作，`ERROR` 是守卫代码有 bug。`stats` 里 `error > 0` 才可报警。

- **加了配置字段但不读是最阴的 bug。** 字段在 dataclass 上存在、默认值也有，但某条路径从没读它——改配置什么也不发生、也不报错。所以 `Policy.from_dict` / `load_config` 都**拒绝未知字段**，每个字段要么有「改它行为必须变」的测试，要么有校验。

- **审计不要加「防篡改」字段，要做链式哈希。** 链的验证成本 O(n)，但能检出改一行、删一行、重排一行三种。一行 append-only 的 JSONL 就够了——能改文件的人本来就能重算全链，链式哈希防的是非授权改动而不是防作者本人。

- **分层依赖用脚本扫 AST 强制，不靠 code review。** 赶时间时一行错的 import 写错了方向代码照样能跑（Python 不在乎循环 import），只有分层在乎。检查器还必须处理相对导入（level 还原）——第一版只认绝对导入，静默失效过。

- **退出码就是契约。** `check` 一条请求看 `$?` 就能分流：0 ALLOW / 2 DENY / 3 ASK（1 一般错误），不用解析输出。这是把四值决策落进 shell 语义的最直接方式。

- **零依赖不是姿态是约束换来的设计。** 没有 YAML 解析器所以配置用 JSON——而 JSON 不支持注释，于是把理由写进 `notes`/`description` 字段（配置里的理由本来就该是数据，程序能读它）。HTTP 服务用 `ThreadingHTTPServer` 手写路由，因为只有 11 个端点，手写反而清晰。

- **示例写错了会立刻在 verify_all 里 FAIL，这就是语料的价值。** 给示例 06 写 `Policy(name='demo', allows=())` 时忘了默认 `languages=('python',)`——结果 bash 示例在语言白名单就被拒（不是能力不足），断言红。逼着回去确认「语言白名单」这一层的存在与语义。**判据：如果一条测试的输入是你自己想出来的，它只证明你的实现符合你的想象。**
