# 儿童识字小报生成器

为 5-9 岁儿童生成识字学习小报的 AI 应用。

## 功能特性

- 🎨 **多场景支持**：超市、医院、公园、学校、动物园、图书馆等场景
- 🔤 **拼音识字**：每个词汇包含拼音和汉字，方便学习
- 📚 **预置词库**：每个场景预置 15-20 个精选词汇
- 💾 **历史记录**：自动保存生成记录，支持重新下载
- 🖼️ **图片缓存**：本地缓存生成的图片，节省流量
- 📱 **响应式设计**：支持手机、平板、电脑等多种设备

## 技术栈

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- IndexedDB

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 配置 API Key

复制 `.env.example` 为 `.env.local`：

```bash
cp .env.example .env.local
```

编辑 `.env.local`，填入你的 Nano Banana Pro API Key：

```
NEXT_PUBLIC_API_KEY=your_api_key_here
```

获取 API Key：https://kie.ai/api-key

### 3. 运行开发服务器

```bash
npm run dev
```

在浏览器中打开 [http://localhost:3000](http://localhost:3000)

### 4. 构建生产版本

```bash
npm run build
npm start
```

## 使用方法

1. 选择场景主题（如超市、医院、公园）
2. 输入小报标题（如《走进超市》）
3. 查看并调整词汇列表
4. 点击"生成识字小报"
5. 等待生成完成，下载图片

## 项目结构

```
├── app/              # Next.js 应用目录
│   ├── layout.tsx    # 根布局
│   ├── page.tsx      # 主页面
│   └── globals.css   # 全局样式
├── components/       # React 组件
│   ├── ui/           # 基础 UI 组件
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── card.tsx
│   │   ├── select.tsx
│   │   ├── loading.tsx
│   │   └── image-preview.tsx
│   ├── ReportGenerator.tsx    # 生成器组件
│   ├── HistoryList.tsx        # 历史记录组件
│   └── VocabularySelector.tsx  # 词汇选择器
├── lib/              # 工具库
│   ├── api.ts        # API 调用封装
│   ├── storage.ts    # IndexedDB 存储
│   ├── prompt.ts     # 提示词处理
│   ├── vocabulary.ts # 预置词库
│   └── utils.ts      # 工具函数
├── types/            # TypeScript 类型定义
│   └── index.ts
└── ai-docs/          # AI 文档
    ├── prompt.md     # 提示词模板
    └── api-nano-bana-pro.md  # API 文档
```

## 部署

### Vercel (推荐)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/literacy-report-generator)

1. Fork 本仓库
2. 在 Vercel 中导入项目
3. 在项目设置中添加环境变量 `NEXT_PUBLIC_API_KEY`
4. 部署

### 其他平台

本项目是纯静态前端应用，可以部署到任何支持静态文件的平台上：
- Netlify
- Cloudflare Pages
- GitHub Pages
- 任何静态文件服务器

## License

MIT
