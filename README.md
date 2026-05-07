# 启动倒计时计时器 (Startup Countdown Timer) - Refactored with Vue 3 + Vite

这是一个使用 Vue 3 (SFC), Vite, 和 Ant Design Vue 开发的现代化倒计时计时器应用。

## 项目特点

- **Vue 3 + Vite**: 使用最新的前端工具链，支持热更新 (HMR) 和极速构建。
- **单文件组件 (SFC)**: 代码结构更清晰，逻辑与样式解耦。
- **Ant Design Vue**: 集成专业的组件库，提供高质量的 UI。
- **翻牌动画**: 实现了平滑的翻牌数字切换效果。
- **响应式布局**: 自动适配手机和桌面端。

## 目录结构

```
.
├── src/
│   ├── components/
│   │   └── FlipItem.vue    # 翻牌组件
│   ├── App.vue             # 主应用组件
│   └── main.js             # 入口文件
├── index.html              # HTML 模板
├── package.json            # 项目依赖
└── vite.config.js          # Vite 配置
```

## 开发与运行

### 安装依赖

```bash
npm install
```

### 本地开发

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```
