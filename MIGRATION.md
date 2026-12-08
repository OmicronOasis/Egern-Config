# 仓库整合与变更记录

## 当前状态

- 唯一公开仓库：`OmicronOasis/Egern-Config`
- 默认分支：`main`
- 公开配置不包含个人机场订阅地址、Token 或密码。
- 私人 Clash 完整配置仍保存在私有仓库 `OmicronOasis/FileRelay`。

用户已删除原来的三个独立公开仓库。原有配置文件已整合到当前仓库，不再要求用户在多个仓库之间切换。

## 整合来源

| 原项目 | 当前保存位置 | 说明 |
|---|---|---|
| 原 Egern-Config | 根目录 `Egern.yaml`、`images/` | 保留原有 Egern 配置及订阅教程 |
| 原 Egern-Lab | `egern/lab/Egern.yaml` | 作为较新候选版保留，未覆盖旧稳定版 |
| 原 MyConfigFile | `clash/legacy/myRules.ini` | 旧版 INI 规则，留作历史参考 |
| 原 shadowrocket-config | `shadowrocket/Aether.conf` | 保留小火箭主配置 |

## Clash Verge 后续整理

- 最新完整 Clash Verge / Mihomo 配置的私人版本保存在私有仓库 `OmicronOasis/FileRelay/ClashVerge.yaml`。
- 公开版本位于 `clash/ClashVerge.yaml`，使用 `example.invalid` 占位地址，不包含个人订阅凭证。
- 已删除多余的 `📊 Usage` 展示策略组，保留真正的 `Subscription` 提供者、手动选择和地区策略组。
- 私人版本通过本地 Merge 覆盖 `proxy-providers.Subscription.url`；不要将 Merge 文件上传到公开仓库。

## 需要保留的边界

1. Egern、Clash Verge / Mihomo、Shadowrocket 使用不同的配置格式。
2. 策略组名称、规则类型、字段名、DNS 标识和规则引用必须保持一致；不要只翻译其中一处。
3. Egern 候选版的订阅入口是 `📊 Usage`，旧稳定版的订阅入口是 `机场订阅`。
4. Clash 公开模板的订阅 URL 是占位地址，必须通过本地 Merge 注入私人订阅。
5. Shadowrocket 的机场订阅与 `Aether.conf` 规则配置分别管理、分别更新。

## 尚未实现的功能

- 尚未建立统一的 Core 数据模型。
- 尚未实现从单一规则源自动生成三个客户端配置。
- 尚未实现自动比较三端规则差异的流水线。
- 当前以统一文档、统一维护约定和人工验证为主。

## 变更记录

### 2026-12-09：四仓库整合

- 将 Egern、Egern Lab、Clash 旧规则和 Shadowrocket 配置整合到一个公开仓库。
- 保留原 Egern 稳定配置，候选版单独存放。
- 小火箭重复文件只保留一份。
- 原独立仓库由用户删除。

### 2026-12-09：Clash 清理与订阅分离

- 删除继承而来的 `📊 Usage` 展示组。
- 保留 `Subscription` 提供者及其引用。
- 公开 Clash 配置改用 `example.invalid` 占位。
- 私人订阅继续保存在私有 FileRelay，并可通过本地 Merge 注入。

### 2026-12-09：中文维护入口

- 首页、客户端说明、迁移记录和检查清单统一改为简体中文。
- 配置注释改为中文。
- 保留客户端要求的配置语法和既有英文策略组名称，不改变规则行为。
