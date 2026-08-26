# 项目常驻指令

> 本文件是 `koishi-plugin-socialism`（红色系列 Koishi 插件生态 monorepo）的常驻开发约定，适用于本仓库内所有会话与任务。全程使用简体中文（回复、注释、提交说明、changeset 均如此）。

## 项目是什么

一套以「红色文化」为主题、面向 [Koishi](https://koishi.chat) 的**插件生态 monorepo**：五个可自由组合的插件，各自独立发布 npm，又通过 Koishi Service 机制深度互操作。开工前先读根目录 `readme.md`（生态架构、包一览、缓存约定），再读对应子包的 `readme.md` 与 `src/`。

| 包 | 职责 |
|----|------|
| `packages/redquote` | 革命导师语录（1200+ 条，零网络），注入 `ctx.redquote` |
| `packages/redarchive` | 中文马克思主义文库抓取，注入 `ctx.redarchive` |
| `packages/redposter` | 宣传画海报库，注入 `ctx.redposter` |
| `packages/redmusic` | 红歌点歌台，注入 `ctx.redmusic` |
| `packages/redpropaganda` | cron 定时推送编排器，消费上面四个服务 |

- 根包 `@socialism/monorepo` 为 private；五个子包均为 `koishi-plugin-*`、peer 依赖 `koishi ^4.17.5`。
- 技术栈：TypeScript 7（tsgo）+ tsdown workspace 模式 + pnpm 10（用 `corepack pnpm`）+ Biome。
- 服务 API 约定统一为 `random` / `pick` / `list` / `send`，改动不得破坏既有签名。
- 缓存约定：`data/redseries/` 放不可再生资产（音频/海报图），`cache/redseries/` 放可再生缓存（文库文档）。

## 工作流与门禁

```bash
corepack pnpm install        # 安装依赖（唯一允许的安装类命令）
corepack pnpm check          # 全量门禁 = biome check . && pnpm typecheck（提交前必跑）
corepack pnpm fix            # biome 自动修复 + typecheck
corepack pnpm lint           # 仅 biome lint .
corepack pnpm format         # 仅 biome format --write .
corepack pnpm typecheck      # 各子包 tsc --noEmit（pnpm -r --if-present）
corepack pnpm build          # 全量构建（tsdown -W）
corepack pnpm test           # 各包测试（当前无测试则跳过）
```

- **门禁硬线**：`pnpm check` 与 `pnpm build` 必须全绿才算完成；小步修改，每完成一个逻辑单元跑一次门禁。
- **typecheck 无需先构建**：tsconfig 带 `customConditions: ["development"]`，`redpropaganda` 对兄弟包的类型引用直接解析到 `packages/*/src/index.ts`（走 package.json 的 `exports.development`），`lib/` 不存在也能过类型检查。
- 绝不手改 `lib/`（构建产物）与 `node_modules/`；源码一律改 `src/`。

## 构建（tsdown workspace 模式）

- 根 `tsdown.config.ts` 是**唯一**构建配置，作为默认值被 workspace 内所有子包继承：CJS 产物（`.cjs`）+ `d.ts`、依赖全部 external、koishi 生态 d.ts 保持外部引用（`neverBundle`）、`@rollup/plugin-yaml` + 自定义 `resolve-yml-locales` 插件把 `locales/*.yml` 内联进产物。
- 源码里 `require("../locales/zh_CN")`（无扩展名）是刻意写法，由构建插件重定向到 `.yml`，不要"修复"它。
```bash
corepack pnpm build                                   # 根目录：tsdown -W，自动发现并构建全部 packages/*
corepack pnpm exec tsdown -W -F koishi-plugin-redquote  # 只构建指定包（-W = workspace 模式，-F = 按包名过滤）
corepack pnpm --filter koishi-plugin-redquote build   # 等价：走子包自己的 build script
corepack pnpm dev                                     # 全部包 watch 模式
```
- 构建后可用 `node -e "require('./packages/<包>/lib/index.cjs')"` 做加载冒烟（redquote 零网络依赖，最适合）。

## 代码风格

- Biome 强制：4 空格缩进、行宽 100、LF、双引号、尾逗号 `all`、自动 organizeImports；linter 开 recommended 且 `nursery.noFloatingPromises` 为 error——异步调用必须 `await`、`.catch` 或显式 `void`。
- `packages/*/assets/`（爬虫生成的数据索引）不参与 Biome 检查/格式化（biome.json `files.includes` 已排除），不要手改这些 JSON。
- TypeScript strict 全家桶：`noUncheckedIndexedAccess`（索引访问要判空）、`exactOptionalPropertyTypes`、`noImplicitReturns`（有返回值的函数所有路径要显式 return）、`erasableSyntaxOnly`（禁参数属性 `constructor(private x)`）、`verbatimModuleSyntax`（类型导入一律 `import type`）。
- 源码按 ESM 解析（`type: module` + NodeNext），**相对导入必须写 `.js` 扩展名**（如 `from "./types.js"`），运行时 `__dirname` / `require` 可用是因为产物为 CJS。
- 涉及 Koishi API 不确定时先查 <https://koishi.chat/zh-CN/guide/> 文档再写码，禁止凭记忆臆造 API。

## Changesets 工作流

多包 monorepo 用 Changesets 联动管理版本，配置在 `.changeset/config.json`（说明见 `.changeset/README.md`）。

- **随改随写（强制，勿攒）**：每次完成一批用户可见改动（feat / fix / 影响发布内容的 refactor），必须随改动在 `.changeset/` 写一个 changeset。攒到发版前必漏，漏写则 `changeset version` 无 pending 条目直接退出。
- 写法：`corepack pnpm changeset` 交互式选择，或手写 `.changeset/<名字>.md`。bump 惯例：新功能 / 破坏性 → minor，修复 → patch。
- **不需要 changeset**：纯 chore——依赖升级、lockfile、文档、构建配置、无行为变化的调整。
- 发版：`corepack pnpm release`（= `changeset version` 升版本 + CHANGELOG → `pnpm build` → `changeset publish`）。**agent 不主动执行 release/publish**，发版由仓库所有者手动进行。

`.changeset/<名字>.md` 模板（frontmatter 声明各包名与 bump 类型，正文用简体中文）：

```md
---
"koishi-plugin-redquote": patch
"koishi-plugin-redpropaganda": minor
---

fix(redquote): 修复随机语录在索引为空时的空指针问题
```

## 与 .github/agents 的关系

`.github/agents/koishi-developer.agent.md` 是给 Copilot 用的**专用子代理**定义（Koishi 插件开发协作者角色），只在以该 agent 身份工作时生效。它成文较早，部分约定已过时（如 `tsc -b` 构建、到 `koishi-app/` 下 `yarn build`、"不使用 changeset"、单引号等）；**以本 AGENTS.md 与当前工具链（tsdown workspace + changesets + biome）为准**，两者冲突时听本文件的。改工具链时记得回头同步那份 agent 文件。

## git 提交流程

1. 提交前必跑 `corepack pnpm check`（必要时先 `corepack pnpm fix`），全绿才提交。
2. `git add -A` 后提交到主分支 `main`（本仓库直接在 main 上工作，不另开分支）。
3. 提交信息用 conventional commits 前缀 + 简体中文说明：`feat:` / `fix:` / `docs:` / `chore:`（参考现有历史）。
4. 用户可见的行为改动随提交附上对应 changeset（见上节）。
5. 提交完成后向用户简要说明改了什么；不执行 push 与 npm 发包。
