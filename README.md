# Coishi-C261

个人博客，记录 Linux、开发工具和一些折腾过程。

- 站点：https://www.koishi.tech
- 框架：[Astro](https://astro.build)
- 主题：[Mizuki](https://gitee.com/matsuzakayuki/Mizuki)

## 本地运行

```sh
pnpm install
pnpm dev
```

构建与预览：

```sh
pnpm build
pnpm preview
```

`pnpm build` 会强制重建 Astro 内容缓存，避免升级依赖后文章 HTML 继续引用旧哈希的样式文件。`satori` 固定在 `0.35.1`：`0.35.2` 的 ESM 入口使用了 `__dirname`，会导致构建失败。

## 内容

文章位于 `src/content/posts/`，关于与友链页面位于 `src/content/spec/`，站点配置位于 `src/config.ts`。

## 许可

- 文章、图片等内容：CC BY-NC-SA 4.0，详见 [LICENSE-CONTENT](./LICENSE-CONTENT)。
- 站点代码与主题：MIT，详见 [LICENSE](./LICENSE)。
