# life-context

长期维护的个人上下文资料库。第一阶段整理录音对话，后续其他资料类型与 `conversation-context/` 并列扩展。本地 Markdown 文件是资料与已确认结论的权威版本。

## 从哪里开始

- [建设方案](docs/plan.md)：目标、目录、复盘层次、隐私边界与扩展路径。
- [录音对话资料库](conversation-context/README.md)：每次录音的归档方式与检索入口。
- [导入约定](conversation-context/IMPORT.md)：供豆包、飞书或其他导出工具读取的落盘规范。自动导出能力尚待核实。
- [助手执行规则](AGENTS.md)：Codex 等工具处理本项目时遵循的约束。

当前没有真实录音，也没有飞书连接或自动化脚本。`inbox/`、`records/`、`reviews/` 和 `context/` 中的个人资料默认不进入 Git 跟踪；如需备份，应另选受控的本地或加密备份方式。

## 目录

```text
life-context/
├── context/                   # 经本人确认、跨资料类型适用的结论
├── conversation-context/
│   ├── inbox/                # 待核对的导出资料
│   ├── records/              # 每次录音一个目录
│   ├── reviews/              # 每周复盘
│   └── templates/            # 记录和单次复盘模板
└── docs/                     # 项目建设方案
```

