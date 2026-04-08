# WSJ Blog

这是基于 [VitePress](https://vitepress.dev/) 构建的个人博客项目，用于记录技术心得、生活随笔以及知识整理。

## 项目特点

- 🚀 **极速构建**：基于 Vite，提供秒级的启动和热更新体验。
- 📝 **Markdown 驱动**：使用 Markdown 编写内容，支持 Vue 组件扩展。
- 🎨 **默认主题**：内置简洁、美观且响应式的文档主题。
- ⚡ **静态生成**：构建后生成纯静态 HTML，可轻松部署到 GitHub Pages、Vercel 或服务器。

## 快速开始

### 安装依赖

建议使用 `npm` 进行安装：

```bash
npm install
```

### 启动开发服务器

运行以下命令并在浏览器中访问 `http://localhost:5173`：

```bash
npm run docs:dev
```

### 项目打包

将项目构建为静态网站：

```bash
npm run docs:build
```

### 本地预览

在本地预览构建后的成品：

```bash
npm run docs:preview
```

## 项目结构

```text
wsj-blog/
├── docs/               # 文档/文章源码目录
│   ├── .vitepress/     # VitePress 配置目录
│   │   └── config.mts  # 站点配置文件
│   ├── index.md        # 首页
│   └── welcome.md      # 欢迎页
├── package.json        # 项目依赖及脚本配置
└── .gitignore          # Git 忽略文件配置
```

