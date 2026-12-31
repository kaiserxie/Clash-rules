# Clash-rules

个人用的 Mihomo / Bettbox 分流规则集，供 Bettbox「分流管理 → 自定义规则集地址」通过 raw 链接加载。

| 规则集 | behavior | format | 用途 |
| --- | --- | --- | --- |
| `ai-rules.txt` / `ai-rules.yaml` | `domain` | text / yaml | AI / LLM 服务（来自 appshubcc/bett-rules `meta` 分支的 `category-ai-!cn`），另加了 `+.hark.com`（Hark Pro）、`+.pickle.com`（Pickle）、`+.picklemem.com`（Pickle Memory）与 `api.stytch.com`（Stytch auth） |
| `meta-rules.txt` / `meta-rules.yaml` | `domain` | text / yaml | Meta / Facebook / Instagram / WhatsApp / Threads（来自 appshubcc/bett-rules `meta` 分支的 `meta`，共 555 条；已含 `+.meta.ai`、`+.metaaiusercontent.com`、`+.metaaivm.com`、`+.muse.ai`、`+.llama.com`） |
| `coloros-reject.txt` / `coloros-reject.yaml` | `classical` | text / yaml | ColorOS / OPPO 纯广告与遥测拦截（共 52 条：4 条 `PROCESS-NAME` + 48 条域名，另含 Jump App 第三方广告 SDK 域名 `zlsdk.1rtb.net`、`jp.ad.gameley.com`、`toblog.ctobsnssdk.com`、`admobile.top`，不含 OPPO AI 与推送/健康域名） |
| `bettbox-nextdns.js` | — | Mihomo 覆写脚本 | 由 appshubcc/Bettbox 内置 `assets/scripts/managed.js` 导出的独立覆写脚本：国内/直连 DNS 改走 NextDNS（`https://dns.nextdns.io/889f35#默认代理`，经默认代理出口绕开移动网络对直连 `dns.nextdns.io:443` 的干扰），`nameserver-policy` 的兜底 `'*'` 也从 `system` 改为 NextDNS（`rule-set:private` 仍用 `system`），`proxy-server-nameserver`（解析订阅节点域名）保留国内 AliDNS / DNSPod DoH（`https://223.5.5.5/dns-query#DIRECT`、`https://doh.pub/dns-query#DIRECT`）以保证节点域名稳定解析，预设 20 个策略组（默认代理、遥测拦截、手动选择、Meta、AI+、FCM、Google、GitHub、Microsoft、Apple、Steam、Twitter、Spotify、AdBlock、直连（IPv4优先）、香港/日本/美国/新加坡、其他节点），遥测拦截用 `coloros-reject`（钉 `@ac0fcef…`，52 条）、AI+ 用 `ai-rules`（钉 `@97feed3…`） |

Raw 链接（`main` 分支）：

- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/ai-rules.txt
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/ai-rules.yaml
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/meta-rules.txt
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/meta-rules.yaml
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/coloros-reject.txt
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/coloros-reject.yaml
- https://raw.githubusercontent.com/kaiserxie/Clash-rules/main/bettbox-nextdns.js
- jsDelivr 镜像（国内手机直接下载用）：https://cdn.jsdelivr.net/gh/kaiserxie/Clash-rules@main/bettbox-nextdns.js

说明：

- 规则文件本身不带出口策略后缀，在 Bettbox 里用「默认出口」指定走哪个策略组。
- `ai-rules.*` 的条目是 Mihomo 域名规则写法：裸域名只精确匹配该域名，`+.domain` 匹配该域名及全部子域名（等同 `DOMAIN-SUFFIX`）。
- `ai-rules.*` 来源：<https://github.com/appshubcc/bett-rules>（`meta` 分支 `geo/geosite/category-ai-!cn`），2026-12-26 同步。
- `meta-rules.*` 来源：<https://github.com/appshubcc/bett-rules>（`meta` 分支 `geo/geosite/meta`），2026-12-31 同步，共 555 条；`+.meta.ai`、`+.metaaiusercontent.com`、`+.metaaivm.com`、`+.muse.ai`、`+.llama.com` 上游已收录，无需另补。
- `bettbox-nextdns.js` 在 Bettbox 里用「覆写脚本 → + → 通过 URL 导入」导入，再到「覆写脚本」页右上角齿轮 →「按配置指定脚本」里选中它，替换「托管模式」。启用托管模式或覆写脚本时，Bettbox 的「覆写 DNS」页会被脚本自带的 DNS 配置接管，NextDNS 就写在脚本的 `chinaDNS` 里。
- 脚本内置的 `coloros-reject` / `ai-rules` 规则集地址是 jsDelivr 带提交号的直链（`coloros-reject` 钉 `@ac0fcef…`、`ai-rules` 钉 `@97feed3…`，国内可达且不吃 `@main` 旧缓存）；规则文件更新后需要把脚本里的提交号改成最新提交号，再在 Bettbox 里对脚本点「同步」。
