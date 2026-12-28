# Clash-ADBlock-Rules

把 [Johnshall / Moshel 的 Shadowrocket 规则集](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever)
**全部 14 个变体**每天自动转换成 Clash（mihomo 内核）可用的规则，发布在本仓库的 `dist` 分支。
你按自己的场景挑一个变体用就行。

上游每天 UTC 23:00 左右重新构建，本仓库 UTC 23:30 跟进。

转换工具已迁移到 Java（Spring Boot 4.2 / JDK 21），产物仍是标准 Clash YAML，客户端无感知。

## 订阅地址（完整）

默认订阅（推荐，白名单 + 去广告）：

```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/config.yaml
```

默认地址等同于 `whitelist-ad` 变体。机器可读的完整清单：

```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/index.json
```

**jsDelivr（国内直连更稳，完整地址示例）：**

```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/config.yaml
```

规则：把 raw 前缀 `https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist`
整体换成 `https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist`，后面的路径不变。
分支地址最长 12 小时缓存，规则最多滞后半天。

## 变体一览

★ = 推荐默认。每份 `config.yaml` 都是完整的 Clash 配置骨架，规则集通过远程 `rule-providers` 引用，
配一次以后自动更新。**注意：配置里只有一个占位节点，不能直接当带节点的订阅用**，
节点接入方式见下方「客户端怎么用」。

表格最后一列是两条短链接：`raw` 是 GitHub raw 原始地址，`jsDelivr` 是国内直连更稳的加速地址。
点击任意一条会跳到下方「一键复制订阅地址」里该变体的位置，完整地址就在代码块中，
代码块右上角自带一键复制按钮。jsDelivr 走分支地址，缓存最长 12 小时，规则最多滞后半天。

| 变体 | 分类 | 说明 | 订阅地址（点击跳转） |
|---|---|---|---|
| 白名单 + 去广告 ★ | 白名单 | top500 里可直连的走直连，其余境外站点走代理，同时拦截广告。日常最通用的选择。 | [`raw`](#user-content-copy-whitelist-ad-raw) / [`jsDelivr`](#user-content-copy-whitelist-ad-jsdelivr) |
| 白名单 | 白名单 | 同上，但不含广告拦截规则。 | [`raw`](#user-content-copy-whitelist-raw) / [`jsDelivr`](#user-content-copy-whitelist-jsdelivr) |
| 黑名单 + 去广告 | 黑名单 | 只代理 GFWList 命中的站点，其余（含国内）全部直连，同时拦截广告。 | [`raw`](#user-content-copy-banlist-ad-raw) / [`jsDelivr`](#user-content-copy-banlist-ad-jsdelivr) |
| 黑名单 | 黑名单 | 同上，但不含广告拦截规则。 | [`raw`](#user-content-copy-banlist-raw) / [`jsDelivr`](#user-content-copy-banlist-jsdelivr) |
| 国内外划分 + 去广告 | 国内外划分 | 按 GeoIP 划内外：境外一律代理，国内直连，同时拦截广告。 | [`raw`](#user-content-copy-cnip-ad-raw) / [`jsDelivr`](#user-content-copy-cnip-ad-jsdelivr) |
| 国内外划分 | 国内外划分 | 同上，但不含广告拦截规则。 | [`raw`](#user-content-copy-cnip-raw) / [`jsDelivr`](#user-content-copy-cnip-jsdelivr) |
| 回国 + 去广告 | 回国 | 反过来的逻辑：国内站点走代理、境外直连。给海外用户访问国内服务用。 | [`raw`](#user-content-copy-backcn-ad-raw) / [`jsDelivr`](#user-content-copy-backcn-ad-jsdelivr) |
| 回国 | 回国 | 同上，但不含广告拦截规则。 | [`raw`](#user-content-copy-backcn-raw) / [`jsDelivr`](#user-content-copy-backcn-jsdelivr) |
| 全局直连 + 去广告 | 特殊规则 | 所有流量直连，只借这份配置的广告拦截能力。 | [`raw`](#user-content-copy-direct-ad-raw) / [`jsDelivr`](#user-content-copy-direct-ad-jsdelivr) |
| 全局代理 + 去广告 | 特殊规则 | 所有流量走代理，只有广告域名被拦。 | [`raw`](#user-content-copy-proxy-ad-raw) / [`jsDelivr`](#user-content-copy-proxy-ad-jsdelivr) |
| 仅去广告 | 特殊规则 | 只拦广告，其余全部直连。上游没有兜底规则，这里补了 `MATCH,DIRECT`。 | [`raw`](#user-content-copy-ad-only-raw) / [`jsDelivr`](#user-content-copy-ad-only-jsdelivr) |
| 综合版 | 特殊规则 | 上游另一套合并规则，黑白名单混合，行为与白名单版接近。 | [`raw`](#user-content-copy-adb-raw) / [`jsDelivr`](#user-content-copy-adb-jsdelivr) |
| 懒人配置 | 懒人 | 34 条按应用大类划分的 RULE-SET 规则 + GEOIP/兜底，规则清单来自 SynlenceLab（构建时本地化）。 | [`raw`](#user-content-copy-lazy-raw) / [`jsDelivr`](#user-content-copy-lazy-jsdelivr) |
| 懒人配置（含策略组） | 懒人 | 同上，另含 AI、流媒体、游戏平台、微软谷歌苹果等 17 个独立分流组。 | [`raw`](#user-content-copy-lazy-group-raw) / [`jsDelivr`](#user-content-copy-lazy-group-jsdelivr) |

### 一键复制订阅地址

点开对应变体，代码块右上角有一键复制按钮（每个代码块只包含一条完整地址）。

<a id="copy-whitelist-ad-raw"></a>
<a id="copy-whitelist-ad-jsdelivr"></a>
<details>
<summary><b>白名单 + 去广告 ★</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/whitelist-ad/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/whitelist-ad/config.yaml
```

</details>

<a id="copy-whitelist-raw"></a>
<a id="copy-whitelist-jsdelivr"></a>
<details>
<summary><b>白名单</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/whitelist/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/whitelist/config.yaml
```

</details>

<a id="copy-banlist-ad-raw"></a>
<a id="copy-banlist-ad-jsdelivr"></a>
<details>
<summary><b>黑名单 + 去广告</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/banlist-ad/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/banlist-ad/config.yaml
```

</details>

<a id="copy-banlist-raw"></a>
<a id="copy-banlist-jsdelivr"></a>
<details>
<summary><b>黑名单</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/banlist/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/banlist/config.yaml
```

</details>

<a id="copy-cnip-ad-raw"></a>
<a id="copy-cnip-ad-jsdelivr"></a>
<details>
<summary><b>国内外划分 + 去广告</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/cnip-ad/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/cnip-ad/config.yaml
```

</details>

<a id="copy-cnip-raw"></a>
<a id="copy-cnip-jsdelivr"></a>
<details>
<summary><b>国内外划分</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/cnip/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/cnip/config.yaml
```

</details>

<a id="copy-backcn-ad-raw"></a>
<a id="copy-backcn-ad-jsdelivr"></a>
<details>
<summary><b>回国 + 去广告</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/backcn-ad/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/backcn-ad/config.yaml
```

</details>

<a id="copy-backcn-raw"></a>
<a id="copy-backcn-jsdelivr"></a>
<details>
<summary><b>回国</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/backcn/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/backcn/config.yaml
```

</details>

<a id="copy-direct-ad-raw"></a>
<a id="copy-direct-ad-jsdelivr"></a>
<details>
<summary><b>全局直连 + 去广告</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/direct-ad/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/direct-ad/config.yaml
```

</details>

<a id="copy-proxy-ad-raw"></a>
<a id="copy-proxy-ad-jsdelivr"></a>
<details>
<summary><b>全局代理 + 去广告</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/proxy-ad/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/proxy-ad/config.yaml
```

</details>

<a id="copy-ad-only-raw"></a>
<a id="copy-ad-only-jsdelivr"></a>
<details>
<summary><b>仅去广告</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/ad-only/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/ad-only/config.yaml
```

</details>

<a id="copy-adb-raw"></a>
<a id="copy-adb-jsdelivr"></a>
<details>
<summary><b>综合版</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/adb/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/adb/config.yaml
```

</details>

<a id="copy-lazy-raw"></a>
<a id="copy-lazy-jsdelivr"></a>
<details>
<summary><b>懒人配置</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/lazy/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/lazy/config.yaml
```

</details>

<a id="copy-lazy-group-raw"></a>
<a id="copy-lazy-group-jsdelivr"></a>
<details>
<summary><b>懒人配置（含策略组）</b></summary>

GitHub raw：
```
https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/lazy-group/config.yaml
```

jsDelivr：
```
https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/lazy-group/config.yaml
```

</details>

## 产物结构

```
dist/
├── config.yaml            默认变体（= whitelist-ad）
├── index.json             变体清单：名称、分类、统计、每个变体的 provider 地址
├── meta.json              构建信息 + content_hash（工作流靠它判断要不要推送）
├── common/adblock.yaml    广告拦截规则（7 个单段广告变体共用，约 2.0 MB）
├── <变体id>/
│   ├── config.yaml        该变体的完整配置
│   ├── direct.yaml        第 1 段直连规则
│   ├── proxy.yaml         第 1 段代理规则
│   ├── direct-2.yaml      第 2 段直连规则（上游 direct / proxy 交错时会分段）
│   └── ...
├── adb/
│   ├── adblock.yaml       综合版的第 1 段广告规则
│   ├── adblock-2.yaml     综合版的第 2 段广告规则（被代理规则隔开）
│   └── proxy-2.yaml       综合版独有的代理规则片段（其余 provider 复用其他变体文件）
└── rulesets/              懒人两个变体引用的 SynlenceLab 清单（构建时本地化，当前 34 份）
```

几个数字（随上游每日变化）：广告规则去重后约 5.7 万条、14 个变体、全部产物约 11 MB。
8 个含广告变体的广告集合完全一致；其中 7 个单段变体共用 `common/adblock.yaml`，
`adb` 的广告块被代理规则隔成两段，单独成 provider（内容集合相同，只是顺序不同）。

## 客户端怎么用

### 方案 A（推荐）：只订阅规则，节点用你自己的

在现有 Clash 配置里追加 [config/rule-provider-snippet.yaml](config/rule-provider-snippet.yaml) 的内容——
几个 `rule-providers` + 十几条 `rules`，改一次，以后规则每天自动更新，节点完全不用动。
片段之间是有顺序的（`direct` → `proxy` → `direct-2`），**不要自行合并或按策略重排**。

### 方案 B：整份配置当订阅

用 [config/proxy-provider-example.yaml](config/proxy-provider-example.yaml) 的思路：
节点通过 `proxy-providers` 拉你的机场 Clash 订阅，规则指向本仓库。
客户端只加一个地址，节点和规则都自动更新。前提是机场提供 Clash 格式订阅；
Shadowrocket 的 `ss://` base64 订阅不是 Clash 格式，拉不了。

### 方案 C：在 Clash App 的「规则集」里直接导入

[Clash](https://apps.apple.com/app/id6794257189)（iPhone / iPad / Mac）的「规则集」支持直接添加链接：
`dist/` 下各变体的规则集文件都是标准 Clash `payload` YAML，粘贴链接即可导入，
App 会自动下载并保持更新，不用整份配置。

以「白名单 + 去广告」为例，在「添加规则集」里依次添加（规则类型选 **Classical**、格式选 **YAML**，
每个规则集的出口策略在详情页设置）：

- 广告拦截（策略：**拦截**）：`https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/common/adblock.yaml`
- 直连（**直连**）：`https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/whitelist-ad/direct.yaml`
- 代理（**代理**）：`https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/whitelist-ad/proxy.yaml`
- 直连（第二段，**直连**）：`https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist/whitelist-ad/direct-2.yaml`
- AppleNews（**代理**）：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/AppleNews/AppleNews.yaml`

添加顺序就是匹配顺序（广告拦截 → 直连 → 代理 → 直连第二段 → AppleNews），
最后在规则方案里补上 `GEOIP,CN,DIRECT`、内网 `IP-CIDR` 直连和 `MATCH,代理` 兜底。

ChatGPT 域名要走代理且避免 QUIC（UDP 443）解析到污染地址：在广告拦截之后、其他规则之前，
依次插入 8 条固定规则——4 条 `AND,((NETWORK,UDP),(DST-PORT,443),(DOMAIN-SUFFIX,openai.com)),REJECT`
（把 `openai.com` 换成 `chatgpt.com` / `oaistatic.com` / `oaiusercontent.com` 各一条，先拦 QUIC 让 App 回退 TCP），
再 4 条 `DOMAIN-SUFFIX,openai.com,代理`（同样覆盖上述 4 个后缀，强制走代理组）。

另外「规则集」模式用的是 App 自己的 DNS 设置：请在配置的 DNS 里选「跟随配置 / 自定义」并使用走代理的 DNS
（与 `config/proxy-provider-example.yaml` 的 `dns` 段一致）。App 默认的自动 DNS（`nameserver: system`）
在国内会把 ChatGPT 域名解析成污染地址。

其他变体不要照抄路径：每个变体具体用哪些规则集文件、分别是什么出口策略，
见 `dist/index.json` 里该变体的 `providers` 与 `config.yaml` 的 `rules`（部分变体共用同一份规则集文件）。
国内拉不动 raw 时，把前缀换成 jsDelivr（`https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist`）。

## 部署状态

- `main` = 代码与工作流，`dist` = 构建产物（永远只有 1 个提交）。
- GitHub Actions 每天 UTC 23:30 自动跑，也可在 Actions 页面手动 Run workflow。
- 工作流自带体检（`java -jar target/clash-rules.jar validate build confs`）：规则类型、provider 声明、
  策略引用、MATCH 兜底、provider 缓存路径唯一性、本地 provider 文件存在性，并逐变体校验「首条匹配」语义与上游一致；
  任何一项不对就直接失败，不会把坏配置推到线上。
- 拉取上游时会校验下载内容是否含 `[Rule]` 段：网络失败重试 3 次；若上游把 CDN 错误页等非配置内容
  提交进仓库（HTTP 200 但内容无效），依次回退到该文件上游最近 10 个提交，仍无效时使用仓库内兜底
  快照 `config/upstream-fallback/<文件名>`（目前仅有 `lazy_group.conf`，2026-12-03 快照；其规则
  只有 SynlenceLab 清单 URL 与 GEOIP/FINAL，域名内容仍每次构建实时抓取），每层回退都会打 warning；
  三者都无效才失败。快照仅作上游事故应急，上游恢复后可直接删除。上游 conf 存在但变体缺产物、
  或某个变体解析到 0 条规则，构建与体检同样直接失败，避免残缺产物被发布。

## 国内网络访问

`raw.githubusercontent.com` 在国内经常被墙，替代方案：

- **jsDelivr**：把 `raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist`
  换成 `cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist`。
  完整示例：`https://cdn.jsdelivr.net/gh/LanConnor/Clash-ADBlock-Rules@dist/whitelist-ad/config.yaml`。

## 设计说明

- **`dist` 分支永远只有一个提交**。每次重建孤儿分支再 force-push，仓库体积不随天数增长，
  raw 地址保持稳定；内容没变化时直接跳过推送（配置头部与 `index.json` 都不写构建时间，
  上游构建时间只记在 `meta.json` 且不参与 `content_hash`，因此内容不变时 `content_hash` 不变）。
- **规则顺序严格保留**：转换时按上游原始顺序，把连续的同策略规则切成片段，每个片段一个
  provider，`RULE-SET` 按原顺序排列。不能按 REJECT / DIRECT / PROXY 分桶后重排：
  上游白名单文件的 direct 与 proxy 是交错的（`direct 101 条 → proxy 389 条 → direct 280 条`），
  重排会让 `adobe.com`、`amazon.com`、`bing.com`、`disney.com`、`imdb.com`、`mozilla.org`
  等 12 个域名从「代理」变成「直连」。
- **provider 缓存路径带变体 id**（`./ruleset/<变体id>-<provider名>.yaml`），
  切换变体时不会复用同名旧缓存。
- **上游数据冲突**：同一域名可能同时被标成代理和直连（如 `amazon.com`、`bing.com`），
  分段后 Clash 的首条匹配结果与 Shadowrocket 完全一致。
- **上游 `sr_ad_only.conf` 没有兜底规则**，转换时补了 `MATCH,DIRECT`，否则未匹配流量行为不确定。
- **第三方规则集**：blackmatrix7 的清单自动换成同仓库的 Clash 版本远程引用（不落库、不再分发）；
  懒人变体引用的 SynlenceLab 清单没有 Clash 版，构建时抓取并本地化到 `dist/rulesets/`
  （当前 34 份，AI 列表约 260 条，包含 `DOMAIN-WILDCARD`）。
- **代理兜底变体的 DNS 与 OpenAI 固定规则**：`MATCH` 指向代理组的变体（whitelist-ad、whitelist、
  cnip-ad、cnip、proxy-ad、lazy、lazy-group）使用「尊重规则」的 DNS 模板——命中 `geosite:cn` 的域名
  走直连的国内 DoH（alidns / doh.pub），其余域名用 `1.1.1.1` 并借助 `respect-rules: true` 经代理组出站；
  `direct-nameserver` 让直连出站的域名解析固定走国内 DoH、不依赖代理。这解决 ChatGPT 等应用走
  QUIC（UDP 443）时，内核必须在本地解析域名、国内 DNS 返回污染地址的问题。同时在广告拦截规则之后
  注入 8 条固定规则：4 条 `AND,((NETWORK,UDP),(DST-PORT,443),(DOMAIN-SUFFIX,…)),REJECT` 只拦
  OpenAI 域名的 QUIC（让客户端回退 TCP），4 条 `DOMAIN-SUFFIX,…,代理` 把 `openai.com` /
  `chatgpt.com` / `oaistatic.com` / `oaiusercontent.com` 明确指向代理组；lazy-group 有自定义 `AI` 组时
  这 4 条指向 `AI` 组，不绕过用户的分组选择。`banlist` / `banlist-ad`（`MATCH,DIRECT`）只额外注入
  4 条 `DOMAIN-SUFFIX,…,代理`（不带 QUIC 拦截），补齐 GFWList 未收录的 `oaistatic.com` 等域名；
  其余直连兜底变体（backcn*、direct-ad、ad-only、adb）DNS 与规则保持原样。注意 `geosite:cn` 策略
  需要 GeoSite 数据库：Clash-Client 自带 `GeoSite.dat`，缺少 GeoSite 数据的内核会直接加载配置失败。
- **`GEOIP,CN,DIRECT` 保持解析**：不加 `no-resolve`。fake-ip 下域名连接的 `DstIP` 为空，
  `no-resolve` 会让 GEOIP 对域名永不命中，未列入名单的国内域名会全部落到代理；且 cnip / backcn
  变体完全依赖 GEOIP 分流。
- **已知差异**：所有 `IP-CIDR` 统一补 `no-resolve`（内网直连规则需要；代价是广告 IP 规则
  只对直连 IP 生效，不参与域名解析后的匹配）；生成的配置默认开启 IPv6（顶层与 `dns` 段均为
  `ipv6: true`），不跟随上游的 `ipv6 = false`；
  源文件的 `[Host]`、`skip-proxy`、`[URL Rewrite]` 和 `[MITM]` 在 Clash 里没有直接对应，
  不做转换（`[URL Rewrite]` 只是 google.cn 的 302，`[MITM]` 是配套项，不影响去广告）。

## 维护

```bash
mkdir -p confs
for f in sr_top500_whitelist_ad.conf sr_top500_whitelist.conf sr_top500_banlist_ad.conf \
         sr_top500_banlist.conf sr_cnip_ad.conf sr_cnip.conf sr_backcn_ad.conf sr_backcn.conf \
         sr_direct_banad.conf sr_proxy_banad.conf sr_ad_only.conf sr_adb.conf lazy.conf lazy_group.conf; do
  curl -fsSL "https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/$f" -o "confs/$f"
done
mvn -q -B -DskipTests package
java -jar target/clash-rules.jar build --conf-dir confs --out build \
  --remote-base https://raw.githubusercontent.com/LanConnor/Clash-ADBlock-Rules/dist
java -jar target/clash-rules.jar meta build confs
java -jar target/clash-rules.jar validate build confs
```

工程使用 Spring Boot 4.2 + JDK 21，入口是 `target/clash-rules.jar`，子命令：
`build`（批量转换）、`sr2clash`（单文件转换）、`meta`（生成指纹；第二个参数传 `confs` 时把上游构建时间记入 `meta.json`）、
`validate`（体检 + 顺序等价校验）、`summary`（运行摘要）。

> 环境要求：JDK 21、Maven 3.9+。迁移后的 Java 产物与之前的 Python 版本逐字节一致。

> GitHub 对公开仓库的定时工作流有限制：连续 60 天没有任何提交会被自动停用。
> 本仓库每天都有 bot 提交，不会踩到。
