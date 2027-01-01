# mes-demo 验证地图（Verification map）

本文件记录本仓当前可执行的验证入口、固定正例/负例与尚未验证的边界，供改动前后定位回归范围。
它是文档，不改变既有行为、验收合同或授权；如与源码/测试不一致，以仓库当前实现与独立审查为准。

## 1. 版本绑定

| 项 | 值 |
| --- | --- |
| 仓库 | `reknottycat/mes-demo`（github） |
| 默认分支 | `main` |
| 地图绑定 commit | `800685f0d9cd1dda8b45fe3ec3c0d7310723daae` |
| 采集日期（UTC） | 2027-01-01 |

## 2. 核心行为、入口与可观察结果

| 核心行为 / 模块 | 具体入口 | 可观察结果 / 已验证事实 | 错误 / 取消 / 边界 |
| --- | --- | --- | --- |
| 扫码绑定→人/机/任务绑定→开始加工→模拟 CNC 周期→ANDON 异常→确认解决→恢复→完工释放装配 | npm test（node --experimental-strip-types --test lib/mes.test.ts） | tests 4 / pass 4，exit 0 | ACCEPT_ROUTING/前置绑定缺失不得接受；ANDON 未解决不得恢复；周期事件不得篡改订单 |
| 类型检查（未运行） | npx tsc --noEmit | 未执行：需要 npm install 安装 typescript/next 等依赖 | 无 node_modules 时不声称 TS 编译通过 |
| 网页演示与 UX 契约（未运行） | npm run dev（localhost:3000）、DESIGN.md、UX-CONTRACT.md、PROTOFORGE-INTEGRATION.md | 未启动 Next 开发服务器/浏览器操作 | 真实 CNC 接入应只标准化设备事件，不直接改状态 |

## 3. 已执行的验证（隔离副本；精确绑定上述 commit）

| 命令（隔离副本） | 退出码 | 结果 | 说明 |
| --- | ---: | --- | --- |
| `npm test` | 0 | node:test tests 4 / pass 4 / fail 0（⚙ env: node v26.13.1，--experimental-strip-types） | 正例/常规检查 |

环境：macOS arm64，Python 3.13.17 / Node v26.13.1 / Apple Swift 6.4.2（按各检查需要）；所有命令在隔离副本内运行，不写远端。

## 4. 固定负例与边界预期

- 未绑定/未开始就接受 CNC 周期 → lib/mes.test.ts 必须拒绝（实测通过）
- ANDON 未解决先恢复 → 必须拒绝（实测通过）
- 把内存态演示当真实 CNC/生产接入 → 必须拒绝（README 边界）
- 安装依赖后 tsc/build 失败 → 必须如实记录，不跳过类型检查宣称通过

## 5. 未验证 / 限制（必须保留，不得当作通过）

- npx tsc --noEmit（未安装依赖）
- npm run dev + 浏览器 UI 交互、API/数据库/真实 CNC 网关
- GitHub Actions（仓库无 workflows）
- 非 Fast 档位回执未核
- CI 状态：本文件所在 PR 的 checks 以平台实时读回为准；若仓库没有相应 workflow，则不存在 CI 结果，不能声称满足「必需 CI 绿」。
- 真实外部系统/生产/模型/设备/支付或交易等环境均未因本文件而获得授权或验证。

## 6. 维护

- lib/mes.ts、lib/mes.test.ts、package.json 或 UX-CONTRACT.md 变化时；真实 CNC 集成方案变更时；main head 变化时。
- 维护触发：默认分支 head 变化，或本文件列出的入口/脚本/测试/策略发生变化时，重新运行并更新绑定 commit 与实测记录。
- 维护者：仓库所有者/维护者；请勿把本文件当作生产验收或合并授权。
