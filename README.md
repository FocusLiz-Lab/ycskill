# YC 创始人知识库 Skill 工具箱

用于创业验证与早期增长。包含独立主入口、学习地图、行动路线、专属流程、IMA检索和更新入口。

## 安装

```text
npx -y skills add FocusLiz-Lab/ycskill -g --all
```

首次使用 `$ycs` 描述目标；也可直接调用子Skill。Python 3.10+ 用于本地证据检索和更新；IMA检索另外需要安装并配置官方ima-skill。普通工作流无需联网。

## 路由

| 路由 | 用途 | 产物 |
|---|---|---|
| `$ycs` | 主入口 | 诊断并执行对应流程 |
| `$ycs-learning-map` | 学习地图 | 能力地图与当前起点；分阶段阅读路径及真实来源；练习成果与检验标准 |
| `$ycs-roadmap` | 行动路线 | 目标与瓶颈诊断；阶段行动及交付物；检查指标、风险与调整条件 |
| `$ycs-idea` | 创业想法筛选 | 想法比较表；关键假设；验证优先级 |
| `$ycs-users` | 用户访谈与需求验证 | 筛选标准；访谈提纲；证据记录表 |
| `$ycs-mvp` | 最小产品与实验 | MVP范围；验证实验；决策条件 |
| `$ycs-growth` | 早期增长与留存 | 指标定义；瓶颈假设；增长实验计划 |
| `$ycs-founder-review` | 创业案例复盘 | 案例时间线；决策复盘；迁移条件 |
| `$ycs-ima` | 明确要求IMA检索 | 来源与证据 |
| `$ycs-update` | 更新全部Skill及原子库 | 更新结果与提交号 |

## 来源与边界

首版包含 1222 条有限来源片段，实际来自 625 个去重来源（候选来源 825 个）。中英文按视频ID或文章URL合并，只取一份，优先完整中文；缺失或明显残缺时回退英文。

首版原子 type=source、confidence=medium，未经逐条人工验证，不是作者已验证结论。source_expert仅表示资料所属知识库；访谈观点需核实实际发言者。方法说明是工作流综合，使用时必须检索实际证据。来源日期和范围见 source-audit.json 与主Skill原子目录 source_catalog.json。

本项目不是作者或机构官方产品，不模仿人设，不承诺收入、健康或投资结果。原始材料权利归其权利人；这里只提供有限来源片段、索引与原创工作流，不打包整篇文稿。

## 更新

调用 `$ycs-update`，或在任意子Skill中明确要求“更新skill和原子库”。检查更新运行当前Skill的 tools/update_skill.py --check。下载固定main提交，写入前备份，失败回滚。

## 未入库来源

- unresolved_identity_not_atomized: 174
- no_unique_qualifying_excerpt: 26

无法确认身份的历史稿件暂不原子化，避免中英文重复；详情见 source_catalog.json。缺口不能理解为已经处理完成。
