# zz-development-documentation

一个用于编写前端业务开发文档的 Agent Skill。它以业务页面为主线，逐页追踪路由、接口调用、请求入参、响应字段和本地缓存行为，并按固定版式生成 Word 开发文档。

## 适用场景

- 为前端业务项目编写或更新开发文档。
- 需要从源码还原页面流程、接口调用链路和缓存读写行为。
- 需要按统一封面、标题、表格和字段样式交付 `.docx` 文档。
- 需要在 Codex、Claude Code 等 Agent 中统一开发文档编写规范。

## 核心约束

- 正文顺序固定为“整体业务流程 → 页面逐项说明 → 跨页补充”。
- 接口说明必须归属于实际调用它的页面，不能用脱离页面的接口清单代替。
- 必须记录请求最终字段、字段来源、前端实际使用的响应字段以及缓存 key、读写时机和用途。
- 源码无法确认的内容必须标注“源码未明确”，不能自行补全协议。
- 默认交付 Word 文档；Markdown 仅作为编辑源或辅助预览。

## CC Switch 安装

在 CC Switch 的 Skill 仓库管理中添加：

| 字段 | 值 |
| --- | --- |
| Owner | `NanLiShuSheng` |
| Repository | `zz-development-documentation` |
| Branch | `main` |
| Subdirectory | `skills` |

添加仓库后，在仓库技能列表中选择 `zz-development-documentation` 安装，并启用需要同步的客户端。

## Skills CLI 安装

```bash
npx skills add NanLiShuSheng/zz-development-documentation
```

安装前可以先查看仓库中的技能：

```bash
npx skills add NanLiShuSheng/zz-development-documentation --list
```

## 仓库结构

```text
zz-development-documentation/
├── README.md
├── skills.sh.json
└── skills/
    └── zz-development-documentation/
        └── SKILL.md
```

`skills` 目录允许仓库后续继续增加其他技能，同时保持每个技能独立、可单独安装。

## 搜索收录

CC Switch 的在线 Skill 搜索使用 `skills.sh` 索引。新 GitHub 仓库不会仅凭创建仓库就自动进入公开搜索；发布后需要被 skills.sh 抓取或产生有效的安装记录。若暂时搜索不到，可以直接通过上面的仓库参数安装，或使用 `npx skills add` 完成首次安装。

技能页面：

```text
https://skills.sh/nanlishusheng/zz-development-documentation
```
