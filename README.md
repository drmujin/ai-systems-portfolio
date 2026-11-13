# AI 系统与自动化工程作品集

作者：`<Your Name>`

本作品集面向关注 AI 应用、智能体编排与工程交付的招聘官，展示如何拆分复杂任务、设计授权边界，以及让长流程可观察、可暂停、可恢复。

四个项目覆盖协作系统、录音处理、实时电话交互和内容制作。每篇以问题、架构、流程与设计取舍组织，附简短英文摘要。这里展示经过脱敏的工程思路，不包含原项目实现或私人业务数据。

## 项目索引

| 项目 | 解决的问题 | 重点能力 | 本页证据边界 |
| --- | --- | --- | --- |
| [多智能体协作系统](projects/multi-agent-assistant/README.md) | 多个专科助手如何在统一授权下协作并避免重复回报 | 消息路由、风险分级、记忆分层、任务委派 | 通用架构设计，不声明生产运行成果 |
| [录音夜跑管线](projects/plaud-nightly-pipeline/README.md) | 如何将录音批次可靠转为可检索知识 | 作业编排、幂等处理、资源互斥、回滚与观测 | 按流程需求整理的公开设计，无运行数据披露 |
| [垂直电话智能体](projects/toha-phone-agent/README.md) | 如何把电话音频、对话决策与克隆声音串成可控交互 | 流式链路、延迟预算、打断、安全门与阶段验收 | 参考方案和离线交付说明，不认定云端或电话链路已验收 |
| [短剧与动态漫制作流程](projects/short-drama-pipeline/README.md) | 如何协调多阶段创作并控制付费生成与返工 | 产物契约、版本追踪、人类审核、质量闭环 | 通用流程设计，不声明已有成片或生产系统 |

建议先阅读多智能体项目了解授权与协作原则，再根据岗位方向选择夜跑管线、电话智能体或内容制作流程。

## 共同的工程思路

```mermaid
flowchart LR
    A[明确目标与边界] --> B[拆分阶段与产物]
    B --> C[校验授权和资源]
    C --> D[执行与状态上报]
    D --> E[质量检查与验收]
    E --> F[交付与复盘]
    D --> G[异常暂停和恢复]
    G --> C
```

- **把授权绑定到动作**：将需要人类决定的范围写清楚，已有授权可以沿任务传递，范围变化重新判断。
- **把状态与结果分开**：进行中、失败和等待状态可以持续上报；最终结果汇总到明确入口，避免重复通知。
- **把恢复作为流程的一部分**：用阶段检查点、影子试跑、版本引用和幂等处理降低重复工作。
- **把目标与证据分开**：延迟预算是设计目标，离线测试、云端实验和真实业务验收各有独立门槛。

## 阅读与复核

目录中的 Markdown 可直接阅读，图表使用 Mermaid。公开技术名只用于说明组件边界，不代表本仓库验证了供应商的全部功能。

在本仓库根目录运行本地扫描：

```bash
bash scripts/scan_sensitive.sh
```

扫描依赖本地 `bash`、支持 PCRE2 的 `rg` 和 `find`，不联网，不创建临时文件。内容、文件名、隐藏文件与被忽略文件都纳入检查，脚本自身没有豁免。规则使用等价正则字符类表达待检文本，避免规则自身触发；设备序列同时检查品牌上下文、序列字段和含数字的长串候选，这只是保守筛查，不声称覆盖厂商所有编码。

返回值为零表示规则未命中；非零表示发现候选项或检查失败。扫描排除版本库内部目录，提交历史与作者信息需要单独复核。自动扫描不能识别所有私人语义，发布前仍须人工阅读全部文档。

## Overview in English

This portfolio presents four sanitized engineering case studies: multi-agent coordination, an overnight recording workflow, a domain-focused phone agent, and a short-form drama production workflow. The focus is on architecture, approval boundaries, observability, recovery, and explicit validation criteria. Design targets are separated from measured results; no production performance claims or private project data are included.
