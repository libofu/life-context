# conversation-context

录音对话资料库。一次录音是一个记录单元；摘要、智能纪要和转写作为该记录的不同来源资料。工具将同一场交流拆成多次录音时，可保留多个记录 ID，并在各自 `record.md` 中注明关联。

## 使用顺序

1. 外部工具按 [导入约定](IMPORT.md) 将原始导出写入 `inbox/`；人工或受控脚本核对来源、重复项和使用边界。
2. 为一条录音建立 `records/<年份>/<稳定记录ID>/`，按 [记录模板](templates/record.md) 填写 `record.md`，原始文件放入 `sources/`。整理后的 `transcript.md` 保留说话人、语言和可追溯位置。
3. 按 [复盘模板](templates/review.md) 写 `review.md`，确认后更新 `index.md`、`actions.md`、`expressions.md`；每周复盘放在 `reviews/`，跨记录模式放在 `patterns.md`。
4. 经多次验证、本人确认且跨资料类型有用的结论，才进入根目录 `context/confirmed.md`。

做生活观察时，按 [项目规则](../AGENTS.md) 核对归属、时间和录音覆盖，再用 [周期模板](templates/period.md) 比较具体经历。可结合 [本人关注点](templates/priorities.md) 和未录音的随手笔记。旧记录缺少新字段时，查看“核对与修订”，不确定处保留为未知，无需批量重写。

所有个人记录和衍生复盘默认被 Git 忽略。没有音频时，仅分析文本能够支持的内容。

