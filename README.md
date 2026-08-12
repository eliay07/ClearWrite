# ClearWrite

**把复杂文字改得精简、直白、自洽，而且读完就懂。**

ClearWrite 是一个面向 Codex 的通用文字优化插件，适用于文章、报告、讲稿、汇报、PRD、课程材料和学术说明。

## 它会做什么

- 把核心结论放到读者最先看到的位置。
- 删除重复和无贡献铺垫，但保留必要事实、限制和证据。
- 将抽象术语翻译成人话，必须保留的术语会立即解释。
- 让每个标题都被正文完整回答，形成从标题到结论的闭环。
- 合并碎片化换行，使用有逻辑连接的连贯段落。
- 只在并列、步骤或对比确实更清楚时使用列表和图表。
- 学术内容缺少来源时标记待补，不编造作者、数据或链接。

## 安装

直接从 GitHub 安装：

```bash
codex plugin marketplace add https://github.com/eliay07/ClearWrite.git
codex plugin add clearwrite@clearwrite
```

安装后开启一个新 Codex 线程。

本地开发时，也可以把第一条命令中的 GitHub 地址替换为本仓库的绝对路径。

## 使用

```text
使用 ClearWrite 优化下面的文字。保留原意和必要事实，
把结论前置、语言变直白，并确保标题和正文形成闭环：

<粘贴文字>
```

需要审查过程时：

```text
使用 ClearWrite 审查这份报告。先指出最影响理解的 3 到 5 个问题，
再输出可直接使用的修订版，并标出需要补来源的位置。
```

## 方法来源

本插件根据用户导师传授的写作原则提炼，保留“精简、直白、自闭环、图文结合、段落连贯”的核心要求。因导师姓名和公开出处尚未提供，当前不作虚构署名；后续获得正式授权信息后可补充鸣谢。

## 仓库结构

```text
.agents/plugins/marketplace.json     Codex marketplace 入口
plugins/clearwrite/.codex-plugin/    插件清单
plugins/clearwrite/skills/           核心 Skill
plugins/clearwrite/references/       详细审校标准
plugins/clearwrite/assets/           输出模板
```

## 许可

当前保留所有权利。公开仓库便于查看和安装，但不自动授予复制、修改或再分发许可。
