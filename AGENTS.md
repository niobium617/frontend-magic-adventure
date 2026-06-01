# AGENTS.md

## 项目概览
前端魔法师 - 游戏化沉浸式前端知识学习网页。将 HTML/CSS/JavaScript/前端综合实战知识点包装为中世纪异世界冒险闯关任务，严格遵循《葬送的芙莉莲》视觉风格。

## 技术栈
- 纯 HTML + CSS + 原生 JavaScript（无框架依赖）
- native-static 模板（coze init）
- Python http.server 提供 5000 端口静态服务
- Google Fonts: Cinzel + Noto Serif SC

## 项目结构
```
/workspace/projects/
├── index.html           # 主页面（含全部 HTML 结构 + JS 逻辑）
├── styles/main.css      # 完整样式（星空背景、状态栏、地图、进度面板、学习页面等）
├── public/
│   ├── map.jpg          # 用户自定义异世界大陆地图
│   ├── village.png      # 新手村图标
│   ├── enter.png        # 地下城图标
│   ├── forest.png       # 死亡森林图标
│   └── castle.png       # 魔王城图标
├── .coze                # 部署配置
├── DESIGN.md            # 设计规范
└── AGENTS.md            # 本文件
```

## 构建与运行
- 开发：`coze dev`（启动 Python http.server 5000 端口）
- 部署：`coze build && coze start`
- 无需依赖安装（纯静态项目）

## 代码风格
- CSS 使用 BEM 风格类名
- JavaScript 使用 ES6+ 语法（const/let、箭头函数、模板字符串）
- 游戏状态集中在 `gameState` 对象中管理
- 所有 UI 更新通过 `updateUI()` 函数统一处理

## 核心交互逻辑
- 4 个关卡：新手村(HTML) → 地下城(CSS) → 死亡森林(JS) → 魔王城(综合)
- 点击已解锁节点 → 打开学习面板，可逐个完成知识点
- 完成所有知识点 → 解锁"完成本关修炼"按钮 → 通关并自动解锁下一关
- 通关触发金色闪光解锁特效
- 经验值/金币/等级随学习进度增长

## 自定义图片素材
- 全部 5 张图片为用户上传，存放在 `public/` 目录
- HTML 中引用路径：`/public/xxx.png`
- 禁止替换为 AI 生成图片或默认圆形节点
