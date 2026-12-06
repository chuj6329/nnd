# nnd

Surge 配置与规则列表备份，**由 DeepSeek 协助维护**。

## 文件说明

| 文件 | 内容 |
|---|---|
| `surge.conf` | Surge 主配置（General / Proxy / Rule 等分段） |
| `AICollection.list` | AI 服务域名集合（OpenAI、Gemini、Claude 等） |
| `deepseek.list` | DeepSeek 相关域名 |
| `telegram.list` | Telegram 相关域名 |

## 订阅地址

原始地址前缀，后面拼上文件名即可：

`https://raw.githubusercontent.com/chuj6329/nnd/main/`

例如 `deepseek.list` 的完整地址就是：

`https://raw.githubusercontent.com/chuj6329/nnd/main/deepseek.list`

国内访问 raw.githubusercontent.com 可能不稳，可换 jsDelivr 前缀：

`https://cdn.jsdelivr.net/gh/chuj6329/nnd@main/`

## 规则集引用

在 Surge 配置里按需引用，策略组名 `节点选择` 是占位，请换成自己配置里真实的名字：

`RULE-SET,https://cdn.jsdelivr.net/gh/chuj6329/nnd@main/AICollection.list,节点选择`

`RULE-SET,https://cdn.jsdelivr.net/gh/chuj6329/nnd@main/deepseek.list,节点选择`

`RULE-SET,https://cdn.jsdelivr.net/gh/chuj6329/nnd@main/telegram.list,节点选择`

## 维护说明

- 内容以自用备份为主，按需增删
- 规则列表为纯域名条目，可直接追加
- 由 DeepSeek 协助整理与维护
