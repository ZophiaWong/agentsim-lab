# agentsim-lab

A lightweight multi-agent simulation platform for defining, running, tracing, and evaluating agent orchestration experiments.

> 一个轻量级 multi-agent 仿真实验平台。用户通过声明式 scenario spec 定义 Agent、工具、通信规则、环境状态和评估指标；平台运行 multi-agent workflow，记录完整结构化 trace，并支持对不同 orchestration 策略进行复现实验和结果比较。

- declarative scenario spec
- stateful simulation environment
- multi-agent orchestration runtime
- trace-based evaluation

```
第一优先级：能通过 scenario spec 快速定义实验
第二优先级：能运行多 agent 编排流程
第三优先级：能记录完整 trace
第四优先级：能基于 trace 做评估和比较
第五优先级：再考虑 UI、DSL、插件化、更多场景
```
