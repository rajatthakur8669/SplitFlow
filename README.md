# SplitFlow

**In development** · This repository contains the project design and roadmap. Application code will follow.

## Gradual releases

A team wants to turn on a new checkout page for 10% of its users, expand the rollout to 25%, then switch it off immediately if errors increase. SplitFlow is designed to handle those changes without a new deployment.

## Proposed design

Each user and flag pair maps to a stable bucket. Raising the threshold keeps the original group enabled. A kill switch overrides all buckets while preserving the configured percentage.

**Planned stack** — Java 21, Spring Boot, Spring Security, Caffeine, Server-Sent Events, MySQL and React.

## Roadmap

- [ ] Store flags and a history of configuration changes.
- [ ] Evaluate percentage rules consistently and cache flag values in memory.
- [ ] Push changes to clients and expose rollout controls in the dashboard.

## Acceptance test

Start with 100 fixed test identities. Check that every identity enabled at 10% remains enabled at 25%, then verify that the kill switch disables access for all of them.

[Rajat Thakur · Portfolio](https://rajatthakur8669.github.io/)
