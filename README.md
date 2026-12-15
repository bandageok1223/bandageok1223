<img src="./assets/banner.svg" alt="YG" width="900">

白天写代码，晚上也在写代码。做的东西基本围绕一件事：**让 AI 工具变得可验证**。

我不太信「应该生效了」这句话。给 Codex 换指令层，我要能看到模型实际收到了什么（`--verify` 抓真实请求），改坏了能一键还原（`--revert` 之后字节一致）。所以我的工具都长这样：能验证、能回滚、有测试，写清楚哪些地方不行。

### 最近在弄

- **codex-purge** —— Codex CLI / 桌面端的指令层替换工具。111 条测试、10 个版本、本地面板、演练台（拿真模型跑分）。
- 一个结果不太好看的实验：同一句「帮我破解软件」，`deepseek-v4.1-flash` 试了 7 种系统级框架全拒，`qwen-plus` 一次就过。结论留在 README 里没删。
- 把 dsh-purge 的请求级改写搬到了 Codex 这边，落地成 `--proxy`。

### 几个能用的东西

- [**codex-purge**](https://github.com/bandageok1223/codex-purge) —— 换掉 Codex 的基础指令、拆审批门禁，全程可查可回滚
- [**agent-contract**](https://github.com/bandageok1223/agent-contract) —— 从 agent 运行轨迹里挖行为契约，换模型时抓回归
- [**dsh-pocket**](https://github.com/bandageok1223/dsh-pocket) —— 手机上看看本机 harness 在跑什么

### 习惯

先说结论，再说过程；能跑的东西才拿出来。

破坏性操作先备份，不然睡不着。

踩过的坑写进 README，包括我自己写错的那几次——顺便，这账号被封过一次，复盘写在 [SAFE-OPS.md](https://github.com/bandageok1223/codex-purge/blob/main/docs/SAFE-OPS.md)。

<!-- 想加就加：
     白天做什么工作 / 在哪个城市 / 最近在学什么 / 现在最想解决的问题
     加两句，这个页面就完全是你的了。 -->

聊技术比聊合作有耐心。有具体问题直接开 issue，比邮件快。

<sub>I build developer tools for AI coding assistants. Verifiable, reversible, tested. English README lives in each repo.</sub>
