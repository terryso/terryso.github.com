---
layout: post
title: "BMAD v7 的迁移系统是 497 行 TOML,而不是代码——真正有趣的是那些不变量"
date: 2026-11-30 19:30:00 +0800
categories: [BMAD, AI-Agent]
tags: [bmad, migration, toml, v7]
---

BMAD v7 随版本发布了一套几乎完全是"规范"而非代码的迁移系统。本周我通读了仓库中的实际文件——下面是它的结构,以及任何大型迁移都值得借鉴的部分。

## 文件在哪里

仓库的 `skills/method/bmod-method/` 目录下有五个 TOML,共 497 行:

- `bmod.toml`(42 行)——模块记录:版本 7.1.0、13 个 skills、`required_skills` 钉死 core-tools bmad >= 7.0.0
- `roster.toml`(76 行)——人格与 party-mode 角色分配
- `retired.toml`(73 行)——重命名与移除清单
- `migration-1.toml`(220 行)——v6 → v7
- `migration-2.toml`(86 行)——v7-preview → v7

`bmad migrate` 按 `<n>` 顺序运行模块的 `migration-<n>.toml`。迁移"引擎"是读取 TOML 的模型;TOML 的职责是让迁移无论如何保持确定性。

## detect → plan → approve → execute

每个迁移文件以只读的 detect 信号开头,按确定性分层:规划目录下的 `epics.md` 或实现目录下的 `sprint-status.yaml` = "确定是 v6";名为 `<epic>-<story>-<slug>.md` 且 frontmatter 带 `route:` 和 `status:` 的故事文件 = v6 构建规格的形状。然后是幂等守卫:只有当 `_bmad/custom/config.user.toml` 的 `[core]` 下没有 `active_initiative`、输出目录中没有 `initiative-*/` 文件夹时,迁移才会生效。已经迁移过?规范原话:说明情况并停止。

## 五条共享不变量

1. **先备份,先于任何其他写入**:把 `_bmad/` 和输出目录拷到 `.v6-v7-migration-backup-<YYYYMMDD-HHMM>/`,并在其中写一个内容为 `*` 的 `.gitignore`。备份"永不提交、永不移动、永不编辑"。
2. 计划获批之前,唯一允许的写入是备份和计划文件本身。
3. 除非用户明确选择,不删除任何东西。
4. 在 git 下,每次移动都用 `git mv`,让历史跟随文件;每步之后提交且提交信息注明步骤名;永不把备份放进暂存区;永不 push。
5. 每一条 checklist 项都要检查并记录结果——规范原话:失败就修复并复检,或者上报;永不跳过。migration-1 的 checklist 有 14 项,包括 `tickets.py status <initiative>` 对每个 initiative 退出码为 0,且故事数与归档的追踪源对账一致。

这是一场按外科手术清单运行的迁移,而不是一个脚本。引擎可以是大模型,恰恰因为 TOML 把真正要紧的东西全部钉死了。

## 值得偷走的细节

- `v6_key = "N-M-<slug>"`——每个迁移后的故事都保留旧键用于检索。带字母的新 id 保持引号:`id = "6a"`。
- 状态映射携带历史:更老的 v6 状态 `drafted` 和 `contexted` 映射为 `ready-for-dev`;其他值的规则是"映射到最接近的;不确定就问用户"。没有静默回退。
- **永不从今天的 HEAD 推断 baseline。** `baseline_revision` 只在旧记录持有可信值时才写入;缺失的 baseline 在报告中披露。这一条规则杀死了整整一类伪造的溯源。
- 未开始的故事的规格文件折叠进 ticket 而不是作为文件移动,理由写在行内:文件写得早,会随着前面的故事改变代码而过时。
- 无法识别的文件被列为"留在原地",注释的结尾是:如果是 BMad 模块写的,那就是该模块的迁移漏掉了,值得提一个 issue。规范把自己的盲区当作 bug 报告。

## retired 清单才是安静的头条

`retired.toml` 记录了 4 个重命名(`bmad-ticket`→`bmad-agent-po`、`bmad-quick-dev`→`bmad-build`、`bmad-dev-auto`→`bmad-build-auto`、`bmad-checkpoint-preview`→`bmad-walkthrough`)和 **63 个被移除的 skill 名**,置于一条不变量之下:**退役的名字永不复用。** setup 会提议删除仍安装着的已移除 skill,并把重命名 skill 的 `_bmad/custom/` 文件搬到新名字下。如果你见过某个工具"重命名"了东西、两个版本之后又在旧名字下发布一个不同的东西——这一行就是解药。

重命名也解释了当前的 roster:`roster.toml` 现在的席位是 Mary(分析师)、John(PM)、**Sofia(PO——由 ticket skill 重命名而来)**、Sally(UX)、Winston(架构师)、Amelia(构建者)。迁移报告告诉用户:Sofia 取代了五个 v6 skill——sprint-planning、create-epics-and-stories、ticket、spec、correct-course。五个 skill 塌缩成一个 agent 加一棵 ticket 树。Roster 机制:带 `skill` 字段的成员只在该 skill 已安装时加入默认 party 房间;不带的成员是只存在于分组中的访客。

## 一个我愿意指出的缺口

TOML 钉死了不变量,但验证输出的 checklist 是由执行迁移的同一个引擎来运行的。如果你移植这套模式:保留 checklist,但把机械性的条目——退出码、故事数、路径解析——做成真正的代码,而不是模型自报。规范已经把断言写好了,它们只是还躺在散文里。
