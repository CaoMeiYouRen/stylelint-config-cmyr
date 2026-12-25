# 依赖安全说明

## domutils 定向 override（2026-12-25）

### 告警与依赖链

- 告警：Dependabot High #71 / #72，`domutils@3.2.2`（GHSA-42h4 / GHSA-67qx）。
- 当前实际链路（运行时）：

  ```text
  stylelint-config-cmyr
  └─ postcss-html@2.0.1
     └─ htmlparser2@9.1.0
        └─ domutils@3.2.2
  ```

- 上游现状：`postcss-html@2.0.1`（npm 最新）仍依赖 `htmlparser2@^9.1.0`；`htmlparser2@9.1.0` 依赖 `domutils@^3.1.0`，暂无可用兼容上游版本直接升级。

### 采用方案

在仓库根 `pnpm-workspace.yaml` 增加限定作用域的 override（非全局无界忽略）：

```yaml
overrides:
  'htmlparser2@9.1.0>domutils': 4.1.2
```

- 仅将 `htmlparser2@9.1.0` 依赖下的 `domutils` 定向解析到修复版本 `4.1.2`，不触碰其他依赖链。
- `pnpm-lock.yaml` 已更新：`pnpm why domutils` 仅显示 `domutils@4.1.2`，锁文件不再包含 `domutils@3.2.2`。
- 仓库级 Dependabot #71/#72 告警在锁文件更新后的默认分支扫描中应自动反映为已修复；**不手动 dismiss 告警**。

### 兼容性评估与验证

- `postcss-html` 是 ESM 包，实际加载 `htmlparser2` 的 ESM 入口；`htmlparser2@9.1.0` 仅通过 `domutils` ESM 模块使用 `getFeed` / `DomUtils` 导出，`postcss-html` 的样式提取使用 `htmlparser2` 的 `Parser` / `Tokenizer`。
- `domutils@4.1.2` 仍导出 `getFeed`、`getOuterHTML`、`findOne` 等 API；Node 26 下通过 `postcss-html` 的 ESM 路径实测加载 `htmlparser2@9.1.0` + `domutils@4.1.2` 并解析 HTML `<style>`/内联 `style` 成功。
- `htmlparser2@9.1.0` 仍使用 `domhandler@5` 创建节点，`domutils@4.1.2` 自身依赖 `domhandler@6`；在 stylelint/postcss-html 使用路径中，postcss-html 仅通过 htmlparser2 的 `Parser`/`Tokenizer` 回调提取样式，不调用 `DomUtils`/`getFeed` 树遍历 API，htmlparser2 不把 domhandler 5 节点传入 domutils 的树遍历 API，故未触发跨版本节点混用，原漏洞路径在本配置使用场景可达性低；override 仍用于消除供应链中受影响的 `domutils@3.2.2` 版本。此兼容性结论仅覆盖当前离线测试与 stylelint 路径，若未来直接调用 `htmlparser2.DomUtils` 树 API 混用节点，需要重新评估。
- 验证结果（2026-12-25，Node v26.13.1）：`pnpm install --frozen-lockfile` 通过；`pnpm test`（先 `tsdown` 构建再 `node:test`，14/14 通过，覆盖 CSS/SCSS/HTML/Vue 测试文件、Vue 伪类、空样式块、SCSS 函数/变量及 8 条关键规则、CJS 构建产物）；`pnpm lint` 通过；`pnpm build` 通过；`pnpm exec stylelint test/test.css test/test.scss test/test.html test/test.vue` 退出 0；`pnpm audit` 生产依赖告警 0（剩余 4 条均为 dev 依赖 minimatch/semver 的既有 moderate 告警）。

### 对下游消费者的限制（重要）

**`pnpm-workspace.yaml` 的 overrides 仅对本仓库安装生效，不会随 npm 包发布或传递给下游消费者。** 安装 `stylelint-config-cmyr` 的下游项目仍会按其自身依赖解析 `postcss-html@2.0.1 → htmlparser2@9.1.0 → domutils@3.2.2`，除非下游在自己的根配置中做等价的定向 override，例如：

```yaml
# 下游项目 pnpm-workspace.yaml
overrides:
  'htmlparser2@9.1.0>domutils': 4.1.2
```

因此：

- 本仓库 Dependabot 告警清零不代表所有下游项目的告警自动清零；下游需各自配置 override（并按自身 stylelint 测试验证）或等待上游修复。
- 真正的跨下游上游修复条件是：`postcss-html` 发布允许 `htmlparser2 >= 11`（依赖 `domutils >= 4`）的兼容版本；届时本库升级 `postcss-html`、移除该定向 override，并重新运行全部验证。

### 复核与移除条件

- 建议复核日期：2027-03-31（或上游 `postcss-html` 发布依赖 `htmlparser2 >= 11` / `domutils >= 4` 的新版本时立即复核）。
- 移除条件：升级 `postcss-html`（及 `stylelint-config-html` 如需要）后锁文件不再解析到 `domutils < 4.1.0`，且全量测试与真实 stylelint 用例通过。
- 若发现 `domutils@4.1.2` 与 stylelint/postcss-html 出现兼容性问题，应回退该 override 并改为登记受控豁免（记录范围、GHSA、路径、低暴露理由与到期日），不得 dismiss GitHub 告警。
