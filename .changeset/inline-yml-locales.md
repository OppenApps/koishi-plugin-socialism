---
"koishi-plugin-redquote": patch
"koishi-plugin-redposter": patch
"koishi-plugin-redmusic": patch
"koishi-plugin-redpropaganda": patch
---

fix: 构建产物内联 `locales/*.yml`，修复插件加载时报 `Cannot find module '../locales/zh_CN'`

迁移到 tsdown 前的 tsc 产物会把源码里的 `require("../locales/zh_CN")`（无扩展名、指向 `.yml`）
原样带到 `lib/*.js`，Koishi 用 `require()` 加载插件时 Node / Bun 无法解析 `.yml`，插件 apply 阶段直接抛错。
当前构建配置已由 `resolve-yml-locales` + `@rollup/plugin-yaml` 在构建期把 YAML 解析为对象内联进 CJS 产物，
此 changeset 用于让上述四个包按修复后的构建重新发版（npm 上现存的 1.2.1 / 1.4.0 / 1.2.1 / 1.2.0 仍是旧产物）。
