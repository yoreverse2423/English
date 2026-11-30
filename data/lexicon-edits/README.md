# 改词数据包

这个目录保存小单词机「DeepSeek 改词」手动上传的数据包，供研发日后提取、校对并升级内置词库。

- 文件名：`<id>.json`，`id` 只含字母、数字和连字符。
- 格式：`schemaVersion: 1`、`kind: "xiaodancici-lexicon-edit"`，字段说明见 [`docs/lexicon-edits.md`](../../docs/lexicon-edits.md)。
- 内容只包含分组和自定义词改动，不包含 API Key、GitHub 令牌、学习进度、每日统计、设置或阅读历史。
- 本目录不存放学生数据；文件由用户在 App 内手动上传，不会自动同步。
