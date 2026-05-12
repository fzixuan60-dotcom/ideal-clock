# 理想时钟 PWA — AI 助手指引

## 项目简介

为 Android 手机开发的「理想时钟」PWA 应用。用户记录真实起床时间，软件通过可自定义的「理想作息时间线」映射出「理想时钟时间」和当天进度。

## 文档索引

| 文档 | 路径 | 用途 |
|------|------|------|
| 需求规格说明 | [docs/requirements.md](docs/requirements.md) | 完整功能需求与边界条件 |
| 技术规格说明 | [docs/tech-spec.md](docs/tech-spec.md) | 技术选型、数据模型、核心算法 |
| UI 设计规范 | [docs/design-spec.md](docs/design-spec.md) | 配色、字体、布局、组件规格 |
| 分步实施计划 | [docs/implementation-plan.md](docs/implementation-plan.md) | 开发步骤与依赖关系 |

## 开发规范

### 代码风格
- HTML/CSS/JS 全部内嵌在 index.html，零依赖
- 使用 2 空格缩进
- CSS 变量管理颜色
- 函数命名用 camelCase
- 不写注释（除非逻辑非显而易见）
- 不使用任何第三方库或框架

### 文件命名
- 全部小写，连字符分隔
- 开发日志以日期命名：`YYYY-MM-DD.md`

### 约束条件
- 纯静态 PWA，不引入 npm/webpack 等构建工具
- 不联网，不请求任何外部资源
- 适配 Android 7.0+ 的 Chrome 浏览器
- 所有数据仅存储在 localStorage

## 工作流程

每次开发会话：
1. 阅读 [docs/requirements.md](docs/requirements.md) 确认需求
2. 阅读 [docs/design-spec.md](docs/design-spec.md) 确认 UI 标准
3. 查看 [docs/implementation-plan.md](docs/implementation-plan.md) 确认当前步骤
4. 按实施计划逐步执行，每步完成后验证
5. 更新 [dev-log/](dev-log/) 中当天的开发日志

## 项目文件夹结构

```
时间转换/
├── CLAUDE.md
├── docs/
│   ├── requirements.md
│   ├── tech-spec.md
│   ├── design-spec.md
│   └── implementation-plan.md
├── dev-log/
│   └── YYYY-MM-DD.md
├── index.html
├── manifest.json
├── sw.js
└── icon-192.png
```
