# SplitFlow

**Completed** · This repository contains project documentation. The application source code is unpublished.

SplitFlow lets a team release a feature to a small group, expand access in stages and switch it off without redeploying.

## How it works

- Consistent hashing assigns each user and flag pair to a stable group. Raising the rollout percentage preserves access for the original group.
- Caffeine caches flag values, and Server-Sent Events push changes to connected clients.
- The React dashboard provides a percentage control, a kill switch and a history of configuration changes.

## Example

A team enables a new checkout page for 10% of users. When it increases the rollout to 25%, the first group keeps access. If errors rise, the kill switch disables the feature for everyone.

**Technology** — Java 21, Spring Boot, Spring Security, Caffeine, Server-Sent Events, MySQL and React.

[Try the interactive example on Rajat Thakur’s portfolio](https://rajatthakur8669.github.io/#splitflow)
