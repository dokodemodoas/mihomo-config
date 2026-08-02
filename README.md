# Mihomo 配置（Clash Verge Rev）

这是一份使用 Sukka Ruleset 的公开 Mihomo 配置骨架。真实订阅地址不要写进本仓库，而应保存在 Clash Verge Rev 的本地 Merge 覆写中。

## 导入配置

在 Clash Verge Rev 中添加下面的远程配置地址：

```text
https://raw.githubusercontent.com/dokodemodoas/mihomo-config/refs/heads/main/mihomo-sukkaw-clash-verge.yaml
```

## 添加订阅

在 Clash Verge Rev 的“全局扩展覆写 / Merge”中添加以下内容；只有一个或两个订阅时，删除不需要的槽位即可：

```yaml
proxy-providers:
  订阅一:
    url: "你的订阅地址 1"
  订阅二:
    url: "你的订阅地址 2"
  订阅三:
    url: "你的订阅地址 3"
```

配置中的所有节点策略组都会汇总这三个 provider。未填写的槽位使用不可连接占位节点，并会被策略组过滤。不同 provider 的节点会自动添加 `[订阅一]`、`[订阅二]`、`[订阅三]` 前缀，以避免重名。

订阅地址需要返回 Mihomo 可识别的 Clash YAML、URI 或 Base64 节点订阅内容。

## 文件

- `mihomo-sukkaw-clash-verge.yaml`：主配置。
- `empty-provider.yaml`：未使用订阅槽位的安全占位 provider。
