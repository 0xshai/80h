# 80H

> Awesome Free & Open Source Tools · 开源免费工具精选

🔗 **在线访问：[80h.cc.cd](https://80h.cc.cd)**

80H 是一个个人维护的工具书签站，收集好用的开源与免费软件，按用途分类，每个条目附一句话说明。风格偏极简：墨色/纸色配色，等宽字体，没有多余的装饰。

## 收录标准

- **优先开源**：条目带「开源」标记的，代码可审查、可自托管
- **也收免费且安全的闭源工具**：无强制付费、无广告骚扰、无捆绑
- **不收**：付费墙后的核心功能、盗版相关工具
- **宁缺毋滥**：同类工具只留最好用的一两个，不为凑数新增分类

## 技术栈

- [Astro](https://astro.build/) + [Starlight](https://starlight.astro.build/)
- [lucide-astro](https://github.com/lucide-icons/lucide) 图标
- pnpm 管理依赖
- 部署在 [Cloudflare Pages](https://pages.cloudflare.com/)，推送到 `main` 后自动构建

## 本地运行

需要 Node.js 和 pnpm。

```bash
git clone https://github.com/0xshai/80h.git
cd 80h
pnpm install
pnpm dev      # 本地预览，默认 http://localhost:4321
pnpm build    # 构建到 dist/
```

## 项目结构

```
.
├── .github/ISSUE_TEMPLATE/   # 推荐工具的 Issue 模板
├── public/                   # 静态资源
├── src/
│   ├── components/           # BookmarkGrid.astro 等组件
│   ├── data/bookmarks.ts     # 书签数据（分类与条目）
│   └── content/              # 页面内容
├── astro.config.mjs
└── package.json
```

## 添加书签

### 在已有分类下加条目

编辑 `src/data/bookmarks.ts`，在对应分类的 `items` 里追加：

```ts
{
  name: "工具名",
  url: "https://example.com/",
  desc: "一句话说明用途与特点",
  opensource: true,   // 闭源工具省略这一行
},
```

### 新增分类

新分类需要同步改几处，缺一处都可能不显示：

1. `src/data/bookmarks.ts`：新增一个 `{ category, icon, items }` 分类块
2. `BookmarkGrid.astro`：在 `import` 里引入对应的 lucide 图标，并在 `iconMap` 与 `colorMap` 中加入分类名
3. `bookmarks.mdx`：页面按这里的标题顺序渲染分类，需要加上新分类的标题与对应的 `BookmarkGrid`

分类名必须在以上几处**完全一致**（包括简繁体）。

## 推荐工具

欢迎通过 [Issues](https://github.com/0xshai/80h/issues) 推荐新工具，请说明：名称、链接、用途，以及是否开源。

## 作者

[@0xshai](https://github.com/0xshai)
