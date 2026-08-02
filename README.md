# Mihomo Configuration for Clash Verge Rev

This is a public Mihomo configuration template using the Sukka Ruleset. Keep real subscription URLs in a local Clash Verge Rev Merge override instead of committing them to this repository.

## Import the configuration

Add the following remote profile URL in Clash Verge Rev:

```text
https://raw.githubusercontent.com/dokodemodoas/mihomo-config/refs/heads/main/mihomo-sukkaw-clash-verge.yaml
```

## Add subscriptions

Add the following to Clash Verge Rev Global Extension Merge. Remove any unused entries when using only one or two subscriptions.

```yaml
proxy-providers:
  Subscription-1:
    url: "YOUR_SUBSCRIPTION_URL_1"
  Subscription-2:
    url: "YOUR_SUBSCRIPTION_URL_2"
  Subscription-3:
    url: "YOUR_SUBSCRIPTION_URL_3"
```

Unused slots use a non-routable placeholder node that is filtered from policy groups. Proxy names receive `[Subscription-1]`, `[Subscription-2]`, or `[Subscription-3]` prefixes to prevent collisions.

Each URL must return Clash/Mihomo YAML, URI, or Base64 node subscription content.

## Policy layout

All user-facing policy groups remain visible. This includes functional groups such as `AI Services`, `Telegram`, streaming groups, `Apple Services`, `Microsoft Services`, `CDN`, and `Speedtest`, as well as `Proxy` and the regional groups.

Each functional group can manually select `Proxy`, any regional group, or `DIRECT` where appropriate. Each regional group is also a manual `select` group containing four automatic choices plus every matching node from all three subscriptions:

```text
Region Auto
Region-S1 Auto
Region-S2 Auto
Region-S3 Auto
```

`Region Auto` applies ordered fallback across all three subscriptions. The three subscription-specific options run `url-test` only within the selected subscription.

The hidden `Region Auto` group is a `fallback` chain in this order:

```text
Subscription-1 -> Subscription-2 -> Subscription-3
```

For every subscription, another hidden `url-test` group first selects the fastest healthy node in that region. This keeps Subscription-1 primary while Subscription-2 and Subscription-3 act as ordered backups.

For example:

```text
AI Services -> Hong Kong -> HK Auto
                         -> HK-S1 Auto
                         -> HK-S2 Auto
                         -> HK-S3 Auto
                         -> a specific Hong Kong node
```

Only the automatic `fallback` and `url-test` helper groups are hidden.

## Health checks

- Subscription providers continuously refresh node health every 180 seconds with a 3-second timeout.
- An active regional `url-test` checks every 120 seconds with a 3-second timeout, a 100 ms switching tolerance, and one allowed failed check.
- An active regional `fallback` checks every 120 seconds with a 3-second timeout and switches after one failed check.
- Subscription contents still refresh every 3600 seconds; this is separate from node health checks.

Inactive hidden regional helper groups remain lazy to avoid unnecessary test traffic. A 100 ms tolerance reduces node switching caused by small latency fluctuations, while the shorter check interval and timeout detect unusable nodes sooner.

## Files

- `mihomo-sukkaw-clash-verge.yaml`: main configuration.
- `empty-provider.yaml`: safe placeholder for unused subscription slots.
