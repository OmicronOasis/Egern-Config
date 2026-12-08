# 代理配置中心

这里是 **OmicronOasis 唯一公开的代理配置仓库**，集中存放 Egern、Clash Verge / Mihomo 和 Shadowrocket 的配置模板。

> **先记住：GitHub 负责公共规则；机场订阅地址由各客户端在本地保存。不要把真实订阅地址、Token 或密码提交到这个公开仓库。**

## 从这里开始：按你使用的客户端选择

| 客户端 | 应该导入的文件 | 订阅放在哪里 |
|---|---|---|
| **Egern（较新候选版）** | [egern/lab/Egern.yaml](./egern/lab/Egern.yaml) | 在 Egern 的「📊 Usage」外部策略组里添加自己的订阅地址 |
| Egern（旧稳定版） | [Egern.yaml](./Egern.yaml) | 在 Egern 的「机场订阅」外部策略组里添加自己的订阅地址 |
| **Clash Verge / Mihomo** | [clash/ClashVerge.yaml](./clash/ClashVerge.yaml) | GitHub 远程配置 + 本地 Merge 覆盖订阅地址 |
| **Shadowrocket（小火箭）** | [shadowrocket/Aether.conf](./shadowrocket/Aether.conf) | 在小火箭里单独添加机场订阅；规则配置单独远程更新 |

### 一键复制远程地址

- **Egern 较新候选版：**  
  `https://raw.githubusercontent.com/OmicronOasis/Egern-Config/main/egern/lab/Egern.yaml`
- **Egern 旧稳定版：**  
  `https://raw.githubusercontent.com/OmicronOasis/Egern-Config/main/Egern.yaml`
- **Clash Verge / Mihomo：**  
  `https://raw.githubusercontent.com/OmicronOasis/Egern-Config/main/clash/ClashVerge.yaml`
- **Shadowrocket：**  
  `https://raw.githubusercontent.com/OmicronOasis/Egern-Config/main/shadowrocket/Aether.conf`

**Egern 版本提示：** 候选版和旧稳定版是两份不同配置，订阅入口名称也不同。不要把两个版本的订阅入口混为一谈。候选版先导入测试，确认常用应用、DNS、手动直连都正常后再作为日常配置。

## 三端订阅怎么添加

### 1. Egern

1. 导入上面的 Egern YAML。
2. 打开 Egern 的「策略组」页面。
3. 较新候选版找到 **📊 Usage**；旧稳定版找到 **机场订阅**。
4. 编辑该外部策略组，添加机场服务商提供的订阅 URL 并保存。
5. 等待节点加载，再检查「🎯 Manual」和地区策略组是否能看到节点。

订阅 URL 保存在 Egern 客户端中，不要写进公开 YAML。Egern 的外部策略组支持通过 URL 加载节点，详见 [Egern 官方中文文档：策略组](https://egernapp.com/zh-CN/docs/configuration/policy_groups/)。

### 2. Clash Verge / Mihomo

1. 在 Profiles 页面添加上面的 GitHub 地址，作为 **Remote（远程配置）**。
2. 新建一个 **Merge（合并配置）**，名称可写「私人订阅」。
3. 在本地 Merge 文件中只覆盖订阅提供者的 URL：

```yaml
proxy-providers:
  Subscription:
    url: "在这里粘贴你自己的机场订阅 URL"
```

4. 保存 Merge，并右键启用。
5. 刷新 GitHub 远程配置，确认 Merge 仍处于启用状态，再检查节点是否加载。

公开 YAML 中的 `example.invalid` 是占位地址，不能直接提供节点。真实订阅地址只放在本地 Merge 或私有备份中。Clash Verge Rev 的 Merge 支持覆盖 `proxy-providers` 等配置字段，详见[官方使用指南](https://clashvergerev.com/en/guide)。

### 3. Shadowrocket（小火箭）

1. 在小火箭首页单独添加机场订阅，确认节点已经加载。
2. 再导入上面的 `Aether.conf` 远程规则配置。
3. 机场订阅负责提供节点；`Aether.conf` 负责策略组和规则分流。
4. 更新规则配置和更新机场订阅是两件事，需要分别刷新。

当前规则会按节点名称筛选香港、新加坡、美国等地区。如果某个地区策略组为空，先检查机场节点名称是否包含对应地区名称或缩写。

## 日常更新：只需要记住这三件事

- **规则变更：** 刷新 GitHub 远程配置。
- **机场节点变更：** 在对应客户端刷新自己的机场订阅。
- **配置异常：** 按照[《维护检查清单》](./维护检查清单.md)检查，不要先去改一堆 YAML 字段。

## 仓库目录

| 路径 | 内容 |
|---|---|
| `Egern.yaml` | Egern 旧稳定版 |
| `egern/lab/Egern.yaml` | Egern 较新候选版 |
| `clash/ClashVerge.yaml` | Clash Verge / Mihomo 公开模板（不含私人订阅） |
| `clash/legacy/myRules.ini` | 旧版 INI 规则，留作历史参考，不是完整 Clash 配置 |
| `shadowrocket/Aether.conf` | Shadowrocket 规则配置 |
| `维护检查清单.md` | 日常更新、检查和故障排查 |
| `MIGRATION.md` | 仓库整合与变更记录 |

## 维护边界

- 三个客户端使用不同的原生配置格式，不能把一份 YAML 直接当成三个客户端通用配置。
- 目前是**统一仓库、分别维护三份客户端配置**；尚未实现中央 Core 自动生成、自动同步或自动化语法检查。
- 策略组名称、规则字段、DNS 标识和规则引用保留现有写法。不要为了中文化而直接翻译这些配置标识，否则可能导致引用失效。
- 说明文档和人工维护注释统一使用简体中文；此前确定的英文策略组名称继续保留，避免破坏现有命名和使用习惯。
