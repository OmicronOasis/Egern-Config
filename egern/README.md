# Egern Config · Egern 特调版

**Egern Config & Rules for iOS — YAML Configuration**

一套经过整理与调试的 Egern 配置文件（YAML），面向 iPhone 和 iPad，提供规则分流、DNS 优化、地区节点自动测速及 OpenAI 专属策略，并附有订阅导入图解教程。

An Egern configuration for iOS and iPadOS featuring rule-based routing, DNS management, automatic regional proxy latency testing, dedicated OpenAI policies, and an illustrated subscription setup guide. Bring your own proxy subscription.

> 本项目仅提供 Egern 配置文件，不提供机场节点、订阅服务或网络服务。

---

## 项目文件

| 文件 | 说明 |
|---|---|
| [Egern.yaml](../Egern.yaml) | 主配置文件 |

## 功能概览

- **DNS 管理**：国内、境外及 OpenAI 相关域名使用独立解析策略。
- **策略分组**：默认、手动选择、香港、新加坡、美国及应用专属策略组。
- **规则分流**：按域名、IP、GeoIP 和远程规则集进行流量分流。
- **延迟测试**：地区策略组定期测试节点延迟。
- **便于维护**：配置按全局设置、DNS、策略组和规则分区。

## 快速开始

1. 在 iPhone 或 iPad 安装并打开 Egern。
2. 从本仓库下载 [Egern.yaml](../Egern.yaml)。
3. 将 YAML 文件导入 Egern。
4. 按照下方教程，在「机场订阅」策略组中添加自己的订阅 URL。
5. 等待节点加载，再选择需要使用的策略组并启动连接。

## 保姆级教程：添加机场订阅

本配置不预置任何机场地址。请使用你自己的订阅 URL。

### 四步图解

![Egern 添加机场订阅四步教程](../images/egern-subscription-guide.png)

### 具体步骤

1. **显示隐藏项**：进入底部「策略」页面，点击右上角圆形三点菜单，选择「显示隐藏项」。
2. **长按订阅策略组**：返回策略列表，找到「机场订阅」卡片并长按。
3. **编辑策略组**：在弹出的菜单中点击「编辑策略组」。
4. **添加订阅 URL**：在「订阅链接」一栏点击「添加订阅 URL…」，粘贴机场服务商提供的订阅地址。
5. **保存并等待**：点击右上角「存储」，返回策略页面，等待订阅更新并加载节点。

> 订阅 URL 通常包含个人账户凭据，请勿将它公开发布、截图分享或提交到公开仓库。

## 策略组说明

| 策略组 | 用途 |
|---|---|
| 机场订阅 | 存放用户自行添加的机场订阅 |
| 直连 | 直接连接，不经过代理 |
| 默认 | 日常流量的默认出口 |
| 手动选择 | 手动选择订阅节点 |
| 香港 | 自动测试符合筛选条件的香港节点 |
| 新加坡 | 自动测试符合筛选条件的新加坡节点 |
| 美国 | 自动测试符合筛选条件的美国节点 |
| Twitter | Twitter 流量策略 |
| Telegram | Telegram 流量策略 |
| OpenAI | OpenAI 相关流量策略 |
| Apple | Apple 相关流量策略 |

## 常见问题

**为什么策略列表里看不到「机场订阅」？**  
先在策略页面右上角菜单中启用「显示隐藏项」，再检查策略列表。

**为什么添加后没有节点？**  
检查订阅 URL 是否完整、是否仍然有效，并尝试在策略组菜单中执行更新。

**为什么地区策略组没有节点？**  
检查订阅中是否包含对应地区的节点，以及节点名称是否符合配置中的地区筛选条件。

## 更新与维护

配置会根据实际使用情况持续调整。请以仓库中的最新 `Egern.yaml` 为准。更新前建议备份当前可用配置。

## 使用须知

- 使用前请确认已安装 Egern。
- 本项目不提供机场订阅，请自行向服务商获取订阅 URL。
- 请勿公开分享含个人订阅信息的配置。
- 远程规则集依赖其上游仓库，规则内容及可用性可能发生变化。
- 请勿随意修改不熟悉的 YAML 字段；修改前建议备份。

---

**Project:** Egern Config · Egern 特调版  
**Config format:** YAML
