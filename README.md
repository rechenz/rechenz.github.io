# rechenz.github.io

热尘的博客源码 —— https://rechenz.github.io

**Astro** + **[Firefly](https://github.com/CuteLeaf/Firefly)** 主题（Firefly 基于 [Fuwari](https://github.com/saicaca/fuwari) 二次开发），部署在 GitHub Pages。

---

## 本地开发

环境要求：**Node ≥ 22.23.0**、**pnpm ≥ 11**（Firefly 的 `preinstall` 脚本会直接拒绝 npm/yarn）。

```bash
pnpm install       # 安装依赖
pnpm dev           # 本地预览 → http://localhost:4321
pnpm build         # 完整构建到 dist/（含 LQIP、字体子集化、Pagefind 索引）
pnpm exec astro build   # 只跑 Astro 构建，快，日常够用
```

## 目录速查

| 路径 | 作用 |
|------|------|
| `src/content/posts/` | 文章（Markdown，**按分类分子目录**：`算法竞赛/`、`游戏开发/`、`技术读物/`、`人工智能/`、`随笔/`） |
| `src/content/spec/` | 关于页 / 友链页 / 留言板内容 |
| `src/config/` | 全站配置：站点信息、导航、评论、看板娘、封面、动效… |
| `public/` | 静态资源：`images/`、`code/`、favicon、看板娘模型（`pio/`） |
| `tools/` | 迁移与校验脚本（见下） |
| `.github/workflows/deploy.yml` | push 到 `main` 自动构建并部署到 GitHub Pages |

## 写文章

文章 front matter 用 Astro 的字段名（注意是 `published`，不是 Hugo 的 `date`）：

```yaml
---
title: 文章标题
published: 2026-09-23T20:00:00+08:00
tags: [算法, 学习笔记]
category: 算法竞赛
image: "api"          # 用随机图当封面，见 src/config/coverImageConfig.ts
---
```

### 分类与 URL

文章按分类放在 `src/content/posts/` 的子目录里，**目录就是源码层面的分类**。URL 完全交给框架默认规则算 —— `src/content.config.ts` 保持上游原样，没有自定义 `generateId`：

| front matter | URL |
|---|---|
| 没有 `slug` | `/post/<分类>/<文件名>/`，如 `/post/算法竞赛/p1653/` |
| 写了 `slug` | `/post/<slug>/`，**分类目录不进 URL** |

路径会过 `github-slugger`：`+` 被去掉、ASCII 转小写（`oi回忆录+退役记` → `随笔/oi回忆录退役记`）。

注意 `category` 字段和目录是两套东西：站点上的分类栏、`/categories/` 页面读的是 front matter 的 `category`，建议与所在目录名保持一致。

`pnpm new-post` 是上游脚本，默认会写入 `slug: <拼音>`，而 `slug` 在框架里优先于路径，会让地址变成扁平的 `/post/<拼音>/`。想要 `分类/文件名` 的形状，建完后删掉那行 `slug:` 即可。脚本也支持带目录的写法（`pnpm new-post "算法竞赛/新题解"`，会自动建目录），但 `title` / `category` 仍要手填。

正文里引用站内图片写绝对路径，例如 `![](/images/<目录>/foo.png)`。

## 从 Hugo 迁移的记录

2026-09-23，本站从 **Hugo + hugo-theme-stack** 整体迁移到 **Astro + Firefly**。

- 迁移脚本：`tools/migrate-to-firefly.mjs`（Hugo page bundle → Astro content collection，含图片搬运与链接改写）
- 迁移当时旧链接一条都没失效：文章地址保持 `/post/<slug>/`，因为 Firefly 默认用 `/posts/`，用 `tools/apply-post-prefix-patch.mjs` 改成了 `/post/`
- 校验脚本：`tools/verify-urls.mjs` 会拿迁移前导出的 URL 基线逐条比对构建产物
- 迁移前的 Hugo 版本保存在 tag `hugo-final` 和分支 `hugo-legacy` 里

**2026-12-11 的变更**：文章改为按分类分目录存放，URL 交给框架默认规则算，分类目录因此进了地址（`/post/算法竞赛/p1653/`），原来扁平的 `/post/<文件名>/` 不再保留。`tools/legacy-urls.txt` 仍是迁移前的历史基线，`verify-urls.mjs` 对它报「失效」属于预期，不是回归。

```bash
node tools/verify-urls.mjs        # 比对历史 URL 基线 + 检查正文里的站内引用
```

## 同步上游主题更新

Firefly 是「整站模板」而不是可插拔主题，所以本站的 `src/` 就是它的代码副本。想跟上上游：

```bash
git remote add firefly https://github.com/CuteLeaf/Firefly.git   # 只需一次
git fetch firefly
git merge firefly/master        # 解决冲突后
node tools/apply-post-prefix-patch.mjs   # 重新打上 /post/ 前缀补丁（幂等）
pnpm build && node tools/verify-urls.mjs # 验证
```

升级时要留意的本站本地改动：

- `/post/` 前缀补丁（`tools/apply-post-prefix-patch.mjs`，会改到 `src/plugins/remark-wiki-link.js` 里的 `/posts/` → `/post/`）
- `src/config/` 里的站点配置
- `src/content/spec/` 里的关于页与友链页
- `src/content/posts/` 的分类目录结构（文章不在根目录下）
- `tools/` 下的迁移与校验脚本，含 `verify-urls.mjs` 改成递归扫描子目录

除此之外，框架文件**尽量保持上游原样**，别为了改 URL 生成规则之类的去动它。目前已核对与上游逐字节一致的：`src/content.config.ts`、`scripts/new-post.js`。

## 许可

主题代码来自 [CuteLeaf/Firefly](https://github.com/CuteLeaf/Firefly)（MIT，见 `LICENSE`）；文章内容版权归作者所有。
