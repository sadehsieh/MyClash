# AGENTS.md

本文件为 `MyClash` 仓库提供项目结构、核心约定与修改规范。

## 1. 项目概述

本仓库专门用于维护 VPN 订阅配置资产，涵盖订阅覆写脚本、分流规则定制、DNS / TUN / Sniffer 调优及后续可能扩展的其他内核配置或静态模板。

当前文件：
- `mihomoScript.js`：单文件、零依赖的 **mihomo（Clash Meta）** 覆写脚本（衍生自 `AIsouler/MyClash`，兼容 Bettbox 等客户端）。
- `README.md`：项目简介。

**扩展约定**：新增其他代理内核脚本或静态配置模板时，应与 `mihomoScript.js` 入口解耦并清晰组织目录或命名。

## 2. 核心脚本结构（`mihomoScript.js`）

### 2.1 静态配置与开关
- **开关与兼容**：`Compatible_With_Bettbox`、`ruleOptionsEnable`（基础/分流/地区策略组与非分流、绕过开关）。
- **绕过配置**：
  - 局域网：`lanDNS`、`lanBypassRules`、`lanExcludeCidrs`
  - Tailscale：`tailscaleMagicDNS`、`tailscaleExcludeInterfaces`、`tailscaleExcludeCidrs`、`tailscaleBypassRules`
  - 自定义域名：`customBypassDomains`、`customBypassDNS`、`customBypassDnsPolicy`、`customBypassExcludeCidrs`、`customBypassRules`
- **规则与节点**：`prefixRules`、`customizeProxies`、`dialerProxyName`（`'链式中转'`）、`excludeFilter`、`blockForeignQuic`、`directProxies`、`iconBaseUrl`、`ruleSetBaseUrl`。
- **归类与模板**：`regionDefinitions`、`rateRegionDefinitions`、`homeRegionDefinitions`、`allRegionDefinitions`、`baseRuleProviders`、`selectBaseOption` / `urlTestBaseOption` / `loadBalanceBaseOption`、`baseGroups`、`serviceConfigs`（`Compatible_With_Bettbox.policyGroupOptions` 由其派生）。

### 2.2 节点过滤与策略组构建
- `filterAndNormalizeProxies(config)`：剔除 `direct`/`reject`/`rematch`、可选高低倍率及非地区节点（`excludeFilter`）；用 `invisibleCharsRegex` 剥离零宽干扰字符后匹配；补全/规范国旗前缀、去重、修复 `dialer-proxy` 并按需应用 `ip-version` 偏好。
- `buildCustomizeGroups(filteredProxies)`：处理自建节点重名（加 `自建-` 前缀），开启 `链式代理` 时挂载 `dialer-proxy` 并建 `链式落地`（否则建 `自建节点`）。
- `buildRegionGroups(filteredProxies, customProxies)`：构建地区/倍率/家宽/`其他节点`组及可选 `<组名>-自动选择`。
- `buildFunctionalGroups(...)`：支持完整模式与 `极简国内外分流模式`，汇总 `priorityRules`、`functionalRules`、`functionalIpRules`、`finalRuleProviders` 及 `默认代理`、各分流组、`漏网之鱼`、`直连`、`链式中转`、`GLOBAL`。

### 2.3 DNS / Hosts 与主入口
- `buildDnsAndHostsConfig(config, filteredProxies)`：按条件将订阅 `hosts` 改写至节点 `server`（`applyHostsToProxies`）；过滤 `commonDnsList` 与本地 `listen` 地址提取私有 DNS 并构建 `proxy-server-nameserver-policy`（可经 `simplifyDomainPolicy` 合并）；组装 `fake-ip`、`fake-ip-filter`、`nameserver-policy`、`hosts`。
- `main(config)`：仅读取订阅 `config.proxies`、`config.dns`、`config.hosts`，从零组装并返回完整 `newConfig`（`dns`、`hosts`、`rules`、`sniffer`、通用参数、`profile`、`ntp`、`tun`、`proxies`、`proxy-groups`、`rule-providers`）。

## 3. 关键约束与易错点

1. **运行环境**：运行于客户端内置 JS 引擎（QuickJS / Goja / V8），**严禁使用 Node.js 内置模块、第三方包或 `import` / `export` / `module.exports`**，必须保留顶层 `function main(config)` 入口。
2. **Bettbox 兼容**：勿破坏 `Compatible_With_Bettbox` 与 `ruleOptionsEnable` 结构；新增分流或地区组须同步在 `ruleOptionsEnable` 与 `serviceConfigs` / `regionDefinitions` 保持键名一致。
3. **规则优先级不可打乱**：`newConfig['rules']` 顺序为
   `lanBypassRules` → `tailscaleBypassRules` → `customBypassRules` → `priorityRules`（`AdBlock`）→ `prefixRules`（私有与国内直连）→ `blockForeignQuic` → `functionalRules` → `geolocation-!cn` → `private_ip` / `cn_ip` → `functionalIpRules` → `MATCH`。
   - `serviceConfigs` 顺序即 `functionalRules` 顺序：**`AI` 必须在 `Google` 之前**（防 Gemini 等命中 `geosite/google`），`FCM`、`YouTube` 同理在 `Google` 前。
4. **绕过 / 直连须四层联动**：
   1. `rules`：高优先级 `DIRECT` 规则；
   2. `dns['fake-ip-filter']`：绕过 Fake-IP；
   3. `dns['nameserver-policy']`：指定直连 / 局域网 / Split-Horizon DNS；
   4. `tun['route-exclude-address']` 与 `sniffer`：
      - TUN 仅支持 IP/CIDR 排除；**`lanExcludeCidrs` 禁止包含 `198.18.0.0/15`（Fake-IP）或 `127.0.0.0/8`（回环）**。
      - **`customBypassDomains` 故意不加入 `sniffer['skip-domain']`**，防止纯 IP 流量经 TUN 时丢弃嗅探到的 SNI/Host 导致无法命中直连规则。
5. **引用完整性与防死循环**：
   - `rules` 中的 `RULE-SET,<name>,...` 与 `dns` 中的 `rule-set:<name>` 须保证已在 `finalRuleProviders` 注册；条件项（如 `googlefcm`）在 `fake-ip-filter` 等处须同步判断开关及 `极简国内外分流模式`。
   - 规则目标须为内置动作（`DIRECT`/`REJECT`/`REJECT-DROP`/`PASS`）或已生成策略组名；区分内置 `DIRECT` 与策略组 `直连`，同时兼顾极简模式开关。
   - 禁止将指向本地 `listen` 的 DNS 写入上游，避免死循环。
6. **隐私与个人定制**：严禁提交真实订阅 URL、UUID/密码、Token 等凭据（示例用占位符）；未获要求不删改既有个人定制（如 `customBypassDomains`、`customBypassDnsPolicy`、`hosts`）。

## 4. 常见修改速查

| 修改需求 | 对应位置 |
| --- | --- |
| 增删自定义绕过域名 / Split-Horizon DNS / CIDR | `customBypassDomains`、`customBypassDNS`、`customBypassDnsPolicy`、`customBypassExcludeCidrs` |
| 增删前置直连或分流规则 | 前置直连改 `prefixRules`；服务专属改 `serviceConfigs[].rules`；最高优绕过改 `customBypassRules` |
| 新增分流策略组 | `ruleOptionsEnable` 加开关 + `serviceConfigs` 合适位置加项（含 `providers` 的 `url`/`path`/`path-in-bundle` 与 `icon`） |
| 调整节点过滤或地区 / 倍率 / 家宽匹配 | `excludeFilter`、`regionDefinitions`、`rateRegionDefinitions`、`homeRegionDefinitions` |
| 调整 DNS / Hosts / TUN / Sniffer | `buildDnsAndHostsConfig` 与 `main` 后半段 |

## 5. 验证方法

本仓库无 `package.json`、构建步骤及自动化测试套件：
- **有 `node`**：执行 `node --check mihomoScript.js`；构造最小 mock 订阅在 `极简国内外分流模式: false/true` 下运行 `main(mockConfig)`，验证无异常且 `RULE-SET`/`rule-set:` 均在 `rule-providers` 中定义、策略组与目标引用有效。
- **有 `mihomo`**：将 `main(mockConfig)` 输出导出为临时 YAML 并运行 `mihomo -t -f <tmp.yaml>`（测后清理临时文件）。
- **缺运行时（如当前仅 Python）**：进行静态核对（语法、开关联动、规则集与策略组引用完整性）并在回复中如实说明未运行的校验项。

## 6. 代码风格与 Git 规范

- **注释**：简体中文，优先解释「原因/约束」（如规则顺序、绕过原理）。
- **JS 格式**：2 空格缩进、单引号、句尾分号、多行对象/数组保留尾逗号；处理节点保持不可变风格（返回新对象）。
- **Commit**：Conventional Commits + 中文说明（`feat: ...`、`fix: ...`、`docs: ...`、`refactor: ...`）。
