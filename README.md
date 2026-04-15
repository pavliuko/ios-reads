# ios-reads

A curated catalog of niche iOS, macOS, and Swift technical posts. The good stuff, hard to find.

## Performance

- [Performance Analytics](https://blog.jacobstechtavern.com/p/performance-analytics) — Crowdsourcing app performance data from real users by integrating thermal, CPU, memory, and battery metrics into your analytics pipeline to catch regressions before users report them. *By Jacob Bartlett.*

## Deep UI

- _UIPortalView — Replicating views and building a warp effect with Apple's private portal API. *By @lazy_var.*
  - [[Part 1](https://t.me/lazy_var/7)] — What `_UIPortalView` is, how it replicates view content via `CAPortalLayer` without copying or snapshotting, and its role in iOS 26's Liquid Glass.
  - [[Part 2](https://t.me/lazy_var/8)] — Building a warp effect (cylindrical edge curl like Telegram's reaction panel) by arranging portal segments along a 3D arc with `CATransform3D`.
