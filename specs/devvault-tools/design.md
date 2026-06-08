# DevVault 设计文档

## 架构

```
┌─────────────────────────────────────────────────┐
│                  index.html (单文件)              │
│  ┌──────────┐  ┌──────────────────────────────┐ │
│  │  CSS     │  │         main                  │ │
│  │  (暗色)  │  │  ┌────────┐  ┌─────────────┐ │ │
│  │          │  │  │sidebar │  │ tool-content │ │ │
│  │          │  │  │ nav    │  │              │ │ │
│  │          │  │  │ search │  │  textarea    │ │ │
│  │          │  │  │ groups │  │  btn-group   │ │ │
│  │          │  │  │        │  │  output      │ │ │
│  └──────────┘  │  └────────┘  └─────────────┘ │ │
│  ┌──────────┐  └──────────────────────────────┘ │
│  │  JS      │                                   │
│  │  TOOLS[] │                                   │
│  │  22个工具 │                                   │
│  │  函数     │                                   │
│  └──────────┘                                   │
└─────────────────────────────────────────────────┘
        零外部依赖 · 零网络请求 · 完全离线
```

## 组件边界

| 组件 | 职责 | 接口 |
|------|------|------|
| TOOLS[] 数组 | 工具注册表，每个工具定义 id/name/icon/group/desc/run() | run() 返回 HTML 字符串 |
| buildNav() | 从 TOOLS[] 生成侧边栏导航 | 读取 TOOLS[]，写入 #navList |
| selectTool(id) | 切换工具，渲染 run() 输出到主区域 | 读取 TOOLS[id].run()，写入 #mainContent |
| filterTools() | 搜索过滤导航项 | 读取 #toolSearch.value，控制 .nav-item display |
| copyText(el) | 复制输出到剪贴板 | navigator.clipboard.writeText() |
| addCopyBtn(id) | 给输出区域添加复制按钮 | DOM 操作 |
| 工具函数(22个) | 各工具的核心逻辑 | 各自操作 DOM 元素 |

## 数据模型

无服务端数据模型。所有数据为用户输入的临时文本，仅在浏览器内存中，刷新即清空。

## 文件结构

```
D:\Coding\DevVault\
├── index.html          # 单文件应用（CSS + JS 内联）
├── README.md           # 项目说明
├── AGENTS.md           # 项目约定
├── product.md          # 产品定位
├── specs/
│   └── devvault-tools/
│       ├── spec.json       # 元数据
│       ├── requirements.md # EARS 需求
│       ├── design.md       # 本文档
│       └── tasks.md        # 任务计划
├── TEST.md             # 测试报告
└── DELIVERY.md         # 交付报告
```

## 需求追溯映射

| 需求 ID | 涉及任务 |
|---------|---------|
| REQ-001 | Task-001 (单文件结构) |
| REQ-002 | Task-002 (侧边栏导航) |
| REQ-003~005 | Task-003 (JSON/Base64/URL) |
| REQ-006 | Task-004 (时间戳) |
| REQ-007~009 | Task-005 (Hash/UUID/密码) |
| REQ-010~012 | Task-006 (正则/Diff/字数) |
| REQ-013 | Task-007 (JWT解析) |
| REQ-014~015 | Task-008 (颜色/Markdown) |
| REQ-016~019 | Task-009 (Cron/HTML/进制/CSS) |
| REQ-020~021 | Task-010 (Lorem/转义) |
| REQ-022 | Task-002 (隐私徽章+复制) |

## 技术约束

- 纯 HTML/CSS/JS，零外部依赖
- CSS 变量驱动暗色主题
- 响应式布局（sidebar 折叠 ≤ 768px）
- 使用 Web Crypto API 做 Hash（SHA-1/SHA-256）
- 使用 crypto.getRandomValues() 做密码/UUID
- 所有事件用 oninput 实现实时反馈
