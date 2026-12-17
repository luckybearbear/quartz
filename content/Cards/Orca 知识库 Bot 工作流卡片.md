---
publish: true
aliases: Orca Bot 卡片 知识库 Bot 工作流
created: 2026-12-16
modified: 2026-12-16
tags:
  - 能力/知识管理
  - 能力/工作提效
  - 工作流
  - Orca
  - ACCESS
cssclasses: ""
---

# Orca 知识库 Bot 工作流卡片

> [!abstract] 用途
> 本卡片是「固化的 Bot 指令」：任何 AI 代理（Orca / Claude 等）接入本知识库时，按此卡片执行捕获、提炼、组织、检索与发布。可直接作为 bot 的系统提示或任务说明引用。

## 一、库定位与结构（ACCESS + PARA + Zettelkasten）

```
📥 Inbox/     收件箱：闪念/原始捕获默认着陆点
Calendar/     日历：Daily notes、时间维度记录
Sources/      来源：外部文献笔记化（Articles/Books/Clippings/...）
Cards/        卡片：原子化常青笔记池（提炼后的知识点）
Atlas/        图谱：MOCs / Bases / Canvas，知识导航
Extras/       附加：Templates / Attachments / Scripts
Spaces/       PARA 空间：
  1-Project/   🚀 有明确目标与截止
  2-Area/      🏢 技术成长 / 投资理财 / 效率工具 / 身心健康
  3-Resource/  📚 主题资源（含 人/）
  4-Archive/   📦 归档
```

**数据流**：`外部 → Calendar(闪念) → 📥 Inbox → Cards(提炼) → (Atlas 组织 | Spaces 行动)`；`Sources → Cards`。

## 二、路由决策树（Bot 收到新内容时按序判断）

1. **闪念 / 未提炼** → `📥 Inbox/<名称>.md`
2. **提炼后的知识点**：
   - 工具 / 技巧 / 工作流 → `Spaces/2-Area/效率工具/`
   - 编程技术 / 命令 / 排障 → `Spaces/2-Area/技术成长/`
   - 投资理财 → `Spaces/2-Area/投资理财/`
   - 纯概念无归属 → `Cards/`
3. **有目标 / 截止的行动** → `Spaces/1-Project/<项目名>/`
4. **人物** → `Spaces/3-Resource/人/<姓名>.md`（极简占位，靠双链聚合）
5. **外部文献** → `Sources/<类型>/`
6. **主题索引（MOC）** → 对应项目文件夹；跨主题「MOC 的 MOC」→ `Atlas/MOCs/`
7. **不确定** → `Cards/`（后续手动整理）

**Cards 纳管原则**：零散先丢 Cards；某主题超 30 张才 PARA 化；Cards 保持 <1000 文件。

## 三、写入规范（每次必须满足）

- **Frontmatter 必填**：`分类`（fileclass，如 `工作流 - fileclass`）、`tags`（至少一个 `能力/*` 标签）、`date created` / `date modified`、`publish: false`。
- **能力标签**（必打其一）：`能力/学习`、`能力/工作`、`能力/知识管理`、`能力/工作提效`、`能力/理财`、`能力/健康管理` 等，对应 2-Area 领域。
- **原子化**：一张卡片一个概念；复杂内容拆多张，用 `[[Cards/双链]]` 组装。
- **双链优先**：`[[笔记名]]` 关联；正文标题下加 `up:: [[上级MOC]]`。
- **中文正文**，技术术语保留英文；结论先行；用自己的话写。
- **Capture 边界**：该记——技术决策及理由、踩坑根因、反直觉认识、可复用方法；不记——闲聊、临时查询、可搜索常识、敏感凭证。

## 四、检索方式（Bot 查询路径）

- 全文搜索：Local REST API `POST /search/simple/`（HTTP **127.0.0.1:27123**，勿用 HTTPS 27124）
- 标签检索：`能力/*`、主题标签；文件名即主题（中文短名）
- 重复检查：写入前先搜索拟用标题，命中则**补充**而非覆盖

## 五、发布流程（人工确认后执行）

1. 笔记 frontmatter 设 `publish: false`（发布开关）
2. 运行 `python publish_by_frontmatter.py`（仓库根目录）
3. 确认敏感文件被排除，仅目标文件进入发布仓库
4. Quartz（Netlify）/ Jekyll（Vercel）自动部署；发布前用 Obsidian「检查失效链接」验证双链

## 六、Bot 行为准则

- 主动建议：完成编码 / 理清思路后，询问是否总结成卡片
- 已有同名笔记：读取后 patch / 补充，不盲目覆盖
- 文件名不用日期前缀（日期在 frontmatter）
- 变更超 20 文件：建议分模块总结
- 始终 `publish: false`，是否发布由人决定

## 相关链接

- [[Cards/卡片笔记]] | [[Cards/常青笔记]] | [[Cards/闪念笔记]] | [[Cards/文献笔记]] | [[Cards/永久笔记]]
- [[Cards/一元化收集]] | [[双链]] | [[Cards/知识图谱]] | [[Cards/赋能环境]]
