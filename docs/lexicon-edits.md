# DeepSeek 改词与回档包

小单词机在「词表 → 我的分组 → DeepSeek 改词」里提供了一个自然语言改词入口：

1. 用户描述要改的分组或词库，例如「把 2026 年高考真题生词打成一个分组叫「2026真题」」。
2. DeepSeek 只返回改动词条和分组的 JSON，网页先在本地解析成可执行的改动，显示中文预览。
3. 用户确认后才应用；应用前自动把当前分组和自定义词保存成「未改」回档包。
4. 应用完成后同一记录里保存「已改」快照。用户可随时回档，也可以手动上传数据包到本仓库。

改词只动自建分组（`state.userGroups`）和自定义词（`state.customWords`），不改内置 `words.js` / `morph-table.js`，不写学习进度。新生成的自定义词也不会自动进入复习。

## 本地回档包

回档包单独放在 localStorage 的 `bcz_lexicon_edit_packs_v1`，不塞进主学习数据 `bcz_vocab_v1`。最多保留约 20 次，超出删除最旧的。

每条记录的主要字段：

```json
{
  "id": "le-mabc123-xy9z",
  "createdAt": 1764550000000,
  "request": "把 2026 年高考真题生词打成一个分组叫「2026真题」",
  "summary": "把 2026 真题生词打成分组「2026真题」",
  "status": "applied",
  "rolledBackAt": 0,
  "uploadedAt": 0,
  "uploadedPath": "",
  "before": {
    "userGroups": [{ "id": "ug:1", "name": "旧分组", "wordIds": ["compulsory-1-u0:exchange"] }],
    "customWords": []
  },
  "after": {
    "userGroups": [{ "id": "ug:1", "name": "旧分组", "wordIds": [] }],
    "customWords": []
  },
  "progressBefore": {
    "progress": {},
    "daily": {},
    "selectedUnits": ["compulsory-1-u0"]
  },
  "ops": [],
  "addedCustomWords": [],
  "updatedCustomWords": [],
  "generationFailures": []
}
```

- `before` / `after` 分别保存应用前、应用后的分组和自定义词。
- `progressBefore` 只在本机用于「同时恢复当时的学习进度」，上传时会剥掉。
- `status` 为 `applied` 或 `rolled-back`。写入过程中短暂出现的 `applying` 如果残留到下次启动，会按 `applied` 处理，仍可用「未改」包回档。
- `generationFailures` 记录需要逐个生成、但生成失败的自定义词，不包含任何密钥。
- 单词 id 是词库内部 id：内置词如 `compulsory-1-u0:exchange`，自定义词如 `custom:serendipity`。

### 回档

- 点某条记录的「回档到未改」会先展开确认。
- 默认只恢复 `before.userGroups` 和 `before.customWords`，保留当前 `progress`、`daily` 和设置。
- 勾选「同时恢复当时的学习进度」后，再恢复 `progressBefore` 的 `progress`、`daily` 和 `selectedUnits`。
- 回档后会清理 `selectedUnits` 中已不存在的 `ug:` 分组 id，并刷新词库缓存。

「导出 / 导入 JSON」是整份学习数据的备份恢复，和这里的改词回档不是同一个机制。

## 上传到仓库

在回档记录上点「上传到仓库」：

- 路径：`data/lexicon-edits/<id>.json`
- 分支：`main`
- 提交说明：`lexicon edit: <summary>`
- 先 GET 取 `sha`，再 PUT；内容未变化或遇到可重试冲突时沿用现有进度上传的处理方式。
- 复用设置页已保存的本机 GitHub 令牌；**不会自动上传**，未保存令牌时只提示去设置页保存。
- 上传只包含改词数据，不包含 API Key、GitHub 令牌、`progress`、`daily`、`settings`、阅读历史或学习统计。

### 上传文件格式（schemaVersion: 1）

```json
{
  "schemaVersion": 1,
  "kind": "xiaodancici-lexicon-edit",
  "id": "le-mabc123-xy9z",
  "createdAt": "2026-12-01T12:34:56+08:00",
  "timezone": "Asia/Shanghai",
  "repository": "yoreverse2423/English",
  "path": "data/lexicon-edits/le-mabc123-xy9z.json",
  "request": "把 2026 年高考真题生词打成一个分组叫「2026真题」",
  "summary": "把 2026 真题生词打成分组「2026真题」",
  "recordStatus": "applied",
  "before": {
    "userGroups": [{ "id": "ug:1", "name": "旧分组", "wordIds": [] }],
    "customWords": []
  },
  "after": {
    "userGroups": [{ "id": "ug:1", "name": "旧分组", "wordIds": [] }],
    "customWords": []
  },
  "ops": [
    {
      "op": "createGroup",
      "groupId": "ug:2",
      "groupName": "2026真题",
      "created": true,
      "groupWordCount": 32,
      "words": ["abandon", "absolute"],
      "missing": ["not-in-lexicon"],
      "addedCount": 2,
      "duplicateCount": 0,
      "truncatedCount": 0,
      "note": ""
    }
  ],
  "addedCustomWords": [],
  "updatedCustomWords": []
}
```

`ops` 是本地解析后的摘要：`words` 使用英文拼写，方便研发提取；`groupId` 只用于追溯。支持的 op：

| op | 说明 |
| --- | --- |
| `createGroup` | 新建分组；同名分组已存在时直接把词加入 |
| `renameGroup` | 分组改名 |
| `deleteGroup` | 删除分组，不删除词条和学习进度 |
| `addWordsToGroup` | 向分组加词；目标不存在时按 `name` 新建 |
| `removeWordsFromGroup` | 从分组移出词 |
| `addCustomWords` | 添加自定义词；完整词条会校验后加入，只有拼写的词在确认后逐个生成 |

`addedCustomWords` / `updatedCustomWords` 保存完整词条（`w`、`ph`、`pos`、`cn`、`col`、`ex`、`wf`、`freq`、`syn` 等），便于日后提取升级内置词库。

## 研发提取建议

1. 从 `data/lexicon-edits/` 读取 `kind: "xiaodancici-lexicon-edit"` 的文件。
2. 优先看 `ops[].words`（英文拼写）和 `after.userGroups` 的分组名、成员 id，避免依赖某台设备的分组 id。
3. 需要补词库时，用 `addedCustomWords` 里的完整词条；先做拼写和字段校验，再合并进内置词表。
4. 不要从这些文件里寻找用户学习进度；上传格式有意不包含进度、设置和令牌。

## 隐私边界

- DeepSeek API Key 和 GitHub 令牌只存在本机 localStorage，不写入源码、文档、备份文件或上传包。
- 发给 DeepSeek 的上下文只有分组名称 / 词数 / 少量例词、词书与单元 id / 名称 / 词数、自定义词数量，不发送整本词库、学习进度或任何密钥。
- 本机回档包里的 `progressBefore` 不会出现在下载的改前 / 改后 JSON 和仓库上传包里。
