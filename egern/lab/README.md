# Egern 较新候选版

本文件是从原 Egern-Lab 仓库整合而来的较新候选配置：

- 配置文件：[Egern.yaml](./Egern.yaml)
- 远程地址：`https://raw.githubusercontent.com/OmicronOasis/Egern-Config/main/egern/lab/Egern.yaml`
- 原始版本提交：`9a1acc050f415936e8deeeb6026969e942df5581`
- 原始更新时间：2026-12-08

## 订阅入口

本配置使用外部订阅策略组 **📊 Usage**，配置中的 `urls: []` 是预留空位。

导入 Egern 后，在「策略组」页面找到「📊 Usage」，编辑该外部策略组，添加自己的机场订阅 URL。不要把真实订阅地址写进公开仓库。

## 测试后再作为日常配置

切换到候选版后，至少检查：

- [ ] 订阅节点成功加载。
- [ ] 「🎯 Manual」能看到节点，并保留 DIRECT。
- [ ] 香港、新加坡、日本、台湾、美国等地区组能正常筛选节点。
- [ ] OpenAI、Telegram、YouTube 等策略组有可用节点。
- [ ] DNS、国内直连和常用网站访问正常。

根目录的 [Egern.yaml](../../Egern.yaml) 是旧稳定版，订阅入口名称为「机场订阅」。两份配置不要混用订阅入口名称。
