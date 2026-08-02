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

All provider-backed policy groups aggregate these three providers. Unused slots use a non-routable placeholder node that is filtered from policy groups. Proxy names receive `[Subscription-1]`, `[Subscription-2]`, or `[Subscription-3]` prefixes to prevent collisions.

Each URL must return Clash/Mihomo YAML, URI, or Base64 node subscription content.

## Files

- `mihomo-sukkaw-clash-verge.yaml`: main configuration.
- `empty-provider.yaml`: safe placeholder for unused subscription slots.
