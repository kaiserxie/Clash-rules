# Clash-rules

个人用的 Mihomo / Bettbox 分流规则集，供 Bettbox「分流管理 → 自定义规则集地址」通过 raw 链接加载。

| 规则集 | behavior | format | 用途 |
| --- | --- | --- | --- |
| `ai-rules.txt` / `ai-rules.yaml` | `domain` | text / yaml | AI / LLM 服务（来自 appshubcc/bett-rules `meta` 分支的 `category-ai-!cn`），另加了 `+.hark.com`（Hark Pro）、`+.pickle.com`（Pickle）、`+.picklemem.com`（Pickle Memory）与 `api.stytch.com`（Stytch auth） |
| `coloros-reject.txt` / `coloros-reject.yaml` | `classical` | text / yaml | ColorOS / OPPO 纯广告与遥测拦截（共 52 条：4 条 `PROCESS-NAME` + 48 条域名，另含 Jump App 第三方广告 SDK 域名 `zlsdk.1rtb.net`、`jp.ad.gameley.com`、`toblog.ctobsnssdk.com`、`admobile.top`，不含 OPPO AI 与推送/健康域名） |

Raw 链接（`main` 分支）：

- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/ai-rules.txt
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/ai-rules.yaml
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/coloros-reject.txt
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/coloros-reject.yaml

说明：

- 规则文件本身不带出口策略后缀，在 Bettbox 里用「默认出口」指定走哪个策略组。
- `ai-rules.*` 的条目是 Mihomo 域名规则写法：裸域名只精确匹配该域名，`+.domain` 匹配该域名及全部子域名（等同 `DOMAIN-SUFFIX`）。
- `ai-rules.*` 来源：<https://github.com/appshubcc/bett-rules>（`meta` 分支 `geo/geosite/category-ai-!cn`），2026-12-26 同步。
