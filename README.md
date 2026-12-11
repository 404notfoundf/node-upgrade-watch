# 节点升级观察站

追踪区块链节点客户端的官方发布，回答三个问题：**是否必须升、哪些节点要升、最晚什么时候升。**

只把新确认或有实质变化的**强制升级**和**紧急安全更新**整理成公开报告。普通版本更新不会刷屏。

**[查看升级报告 → Issues](https://github.com/404notfoundf/node-upgrade-watch/issues)**

## 监控范围

| 网络 | 客户端 | 关注重点 | 官方发布 |
| --- | --- | --- | --- |
| Aleo | snarkOS | 共识版本、激活区块、同步与节点兼容性 | [Releases](https://github.com/aleo-labs-protocol/snarkOS/releases) |
| Alephium（ALPH） | Alephium Full Node | 网络升级、区块与交易验证、节点同步 | [Releases](https://github.com/alephium/alephium/releases) |
| Bitcoin（BTC / XBT） | Bitcoin Knots | 节点安全、兼容性与影响运行的变更 | [Releases](https://github.com/bitcoinknots/bitcoin/releases) |
| Tari | Minotari | Base Node、钱包数据迁移与 gRPC 兼容性 | [Releases](https://github.com/tari-project/tari/releases) |
| Ethereum | Lighthouse | 共识层与验证者客户端、分叉激活 | [Releases](https://github.com/sigp/lighthouse/releases) |
| Ethereum | Teku | 共识层与验证者客户端、分叉激活 | [Releases](https://github.com/Consensys-Incorporated/teku/releases) |
| Ethereum | Geth（go-ethereum） | 执行层、分叉激活与 Engine API 兼容性 | [Releases](https://github.com/ethereum/go-ethereum/releases) |

默认关注主网。测试网只在官方明确要求升级或公布实际激活安排时单独标注，例如 **Ethereum Hoodi**。测试网候选版不视为主网推荐版本。Ethereum 同一次升级涉及多个客户端时，尽量合并到一份报告，并分开列出共识层与执行层要求。

## 如何判断要不要升

| 分级 | 判断依据 |
| --- | --- |
| **必须升级** | 官方明确要求，或旧版无法兼容已确定的网络激活规则。 |
| **紧急安全更新** | 官方安全公告或高优先级补丁表明受影响节点应尽快升级；不等同于有硬分叉截止时间。 |
| 建议升级 | 修复重要运行问题，但没有证据表明旧版必须在某个时间前更换。 |
| 可暂缓 | 常规改进，没有明确的紧急处理要求。 |
| 待确认 | 官方信息不足或相互冲突，不把“最新版本”直接判成“最低必升版本”。 |

每天检查官方 Releases、安全公告和网络升级通知。发布说明不清楚时，对照上游版本差异；没有变化就不发报告。这不是实时告警服务，也不会替任何人升级节点。

每份告警会尽量注明：**适用网络和节点角色、受影响版本和升级目标、截止区块或 epoch、北京时间与 UTC、不升级的后果、建议操作、官方出处**。如果官方按链上高度或 epoch 激活，以该条件为准，时间仅供参考。

## 订阅 GitHub 邮件

1. 在仓库右上角选择 **Watch → Custom → Issues** 并保存。
2. 在 [GitHub 通知设置](https://github.com/settings/notifications) 中，确认 **Watching** 已勾选 **Email**。
3. 也可以只打开某条 Issue，点 **Subscribe** 跟踪该事件。

邮件由 GitHub 按订阅者自己的设置投递；本仓库不收集邮箱，不维护邮件名单。

> 公开报告只整理可核实的上游信息。部署或升级前，请以官方公告为准，并核对自己正在运行的客户端、版本和网络。
