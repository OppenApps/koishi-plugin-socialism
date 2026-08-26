# Changesets

本目录由 [Changesets](https://github.com/changesets/changesets) 管理：每次完成一批用户可见改动（feat / fix / 影响发布内容的 refactor）时，随手写一个 changeset，不要攒到发版前。

用法：运行 `pnpm changeset` 交互式选择受影响的包与 bump 类型（patch / minor / major），或直接按下述模板手写 `.changeset/<名字>.md`。发版时在根目录运行 `pnpm release`（= 消费 changeset 升版本 → 构建 → 发布）。

changeset 模板（frontmatter 声明各包名与 bump 类型，正文用简体中文描述改动）：

```md
---
"koishi-plugin-redquote": patch
"koishi-plugin-redpropaganda": minor
---

fix(redquote): 修复随机语录在索引为空时的空指针问题
```
