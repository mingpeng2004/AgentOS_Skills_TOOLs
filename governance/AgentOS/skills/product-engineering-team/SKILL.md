---
name: product-engineering-team
description: "机电产品全栈研发团队能力集。提供 PM（项目统筹）、MD（机械设计）、EE（电气/电子工程）、FW（固件）、SW（软件）五张学科角色卡，挂在 policies/ROLE-ROUTING.json 的 PM/MD/EE/FW/SW 角色 ID 上，与 coordinator + A1-A10 流程角色正交配合使用，适用于寿命试验机及后续机电一体化专案。"
metadata:
  version: "1.0.0"
---

# 机电产品全栈研发团队（Product Engineering Team）

> **本目录是 AgentOS 的 bundled provider**，为机电一体化产品（机械 + 电气 +
> 固件 + 软件）提供**学科角色**能力。它与 `ming-systems` 的 Coordinator +
> A1–A10 **流程角色**正交：流程角色管"怎么推进与把关"，学科角色管
> "这个专业怎么做"。

> **注册状态**：本 Skill 在 `policies/SKILL-REGISTRY.json` 中登记为 provider
> `product-engineering`，支撑能力 `meta-role-dispatch`（学科角色分派，
> `availability=protocol`）。角色卡声明的 candidate 能力（`hw-schematic-review`、
> `hw-drc`、`hw-bom-audit`、`hw-si-pi`、`mech-sim`、`emb-misra`、
> `sw-threat-model` 等）**不随本 Skill 部署**，一律保持阻塞并显式报告缺口。

## 0. 唯一事实源

| 内容 | 位置 |
|---|---|
| 角色定义与路由 | `policies/ROLE-ROUTING.json`（PM/MD/EE/FW/SW 五条） |
| 角色卡 | `skills/product-engineering-team/references/roles/*.md` |
| 流程角色与组合规则 | `protocols/ROLE-ROUTER.md` |
| 能力 ID 全集 | `policies/SKILL-REGISTRY.json` |
| 证据与真实 | `protocols/TRUTH-AND-EVIDENCE.md` |
| 嵌入式/固件画像 | `profiles/EMBEDDED.md` |
| 推导纪律 | `protocols/DERIVATION-DISCIPLINE.md` |

**知识库只读**：角色卡是行为契约，不含项目数据、凭据或机器配置。

## 1. 角色卡格式

与 `ming-systems` 相同：frontmatter 必含 `name`（= 文件名）与
`metadata.role_id`；正文四段：行为准则 → 产出 → 自检段 → 边界。
路由按 `role_id` 匹配，不按文件名猜。

## 2. 角色清单

| role_id | 名称 | 角色卡 | 覆盖能力组 | 默认执行端 |
|---|---|---|---|---|
| PM | 项目统筹 | ming-pm | planning + knowledge | ming-systems |
| MD | 机械设计 | ming-md | mechanical + manufacturing | ming-systems |
| EE | 电气/电子工程 | ming-ee | hardware | ming-systems |
| FW | 固件 | ming-fw | embedded | ming-systems |
| SW | 软件 | ming-sw | software | ming-systems |

## 3. 学科角色 × 流程角色的配合矩阵

- 每个学科 Unit 仍由 Coordinator 拆解分派，并至少配 **A4（测试验证）** 独立复核；
  交付前过 **A5（质量审计）**，多板/多域汇流处过 **A10（集成验证）**。
- 学科角色**不替代**流程角色：MD/EE/FW/SW 的产物是"专业实现 + 自验证据"，
  "问题是否已解决"永远由 A4/A10 用外部产物判定。
- 硬件相关 Unit 一律再读 `profiles/EMBEDDED.md`：编译/主机测试是 E2，
  仿真/HIL 是 E3，烧录/运动/上电/用户验收要 E4。

## 4. 路由

```bash
python bin/agentos_skills.py role-route --task "<任务描述>" --project <项目根>
```

返回候选角色、命中触发词与建议执行端。路由是**建议**，不是自动分派 ——
分歧必须由 coordinator 收敛。

## 5. 边界

1. 角色卡是行为契约，不携带产品数据、凭据或机器配置。
2. 角色路由不构成执行授权；安全确认不超时放行。
3. 证据等级由 `protocols/TRUTH-AND-EVIDENCE.md` 判定，不由角色自称。
4. 能力为 `candidate` 的项（如 mech-sim、hw-si-pi、emb-misra）只表示
   专科实现/校验工具尚未部署，**保持阻塞并显式报告缺口**，
   不得用"多个角色赞同"冒充已验证。
