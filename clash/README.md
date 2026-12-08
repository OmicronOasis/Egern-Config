# Clash Verge / Mihomo 使用说明

## 一、导入公开配置

在 Clash Verge Rev 的 Profiles 页面添加 Remote（远程配置），地址为：

`https://raw.githubusercontent.com/OmicronOasis/Egern-Config/main/clash/ClashVerge.yaml`

这份公开配置不包含你的真实机场订阅地址，`example.invalid` 是有意设置的占位地址。

## 二、用本地 Merge 注入私人订阅

**不需要修改 GitHub，也不需要把订阅地址发给任何人。**

1. 在 Profiles 页面点击 New，选择 Merge。
2. 名称可填写「私人订阅」。
3. 将下面的内容粘贴到 Merge 配置中，并替换成自己的订阅 URL：

```yaml
proxy-providers:
  Subscription:
    url: "在这里粘贴你自己的机场订阅 URL"
```

4. 保存 Merge。
5. 右键该 Merge 配置，选择 Enable（启用）。
6. 刷新 GitHub Remote 配置，确认 Merge 仍然启用。
7. 打开 Proxies，检查节点是否已经加载。

本仓库的主配置使用的提供者名称是 `Subscription`。Merge 中的名称必须完全一致。只覆盖 `url` 即可，其他更新周期、筛选和健康检查参数继续使用主配置中的设置。

参考：[Clash Verge Rev 官方使用指南：Merge 配置](https://clashvergerev.com/en/guide)。

## 三、日常更新规则和订阅

- **更新规则：** 刷新 GitHub Remote。
- **更新机场节点：** 刷新订阅提供者，或按机场服务商要求更新订阅。
- **不要删除 Merge：** 它保存着本地私人订阅地址。
- **不要把 Merge 文件上传到公开仓库：** 文件里包含个人订阅凭证。

## 四、快速排查

| 问题 | 检查方法 |
|---|---|
| 没有节点 | 确认 Remote 已选中、Merge 已启用、订阅 URL 已替换占位地址 |
| 更新后节点消失 | 检查 Merge 是否仍启用，以及 `Subscription` 名称是否一致 |
| 地区组为空 | 检查机场节点名称是否符合配置中的地区筛选条件 |
| 导入报错 | 先禁用 Merge，确认 Remote 主配置本身可用，再检查 Merge 内容 |

## 五、旧版文件

`legacy/myRules.ini` 是历史 ACL4SSR / SubConverter 风格的 INI 规则文件，不是完整的 Clash Verge YAML。正常使用当前配置时不需要导入它。
