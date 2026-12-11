# 📘 Backend Handbook

> **Backend concepts, explained by the problem they solve, not by the definition they come with.**

Welcome! This is my **living handbook** for backend engineering. From time to time I share what I've picked up working as a backend engineer: one concept, one page, with the *why* before the *what*, and a diagram to make it stick.

It's not a course and it's never "finished". New pages get added whenever there's something worth writing down.

---

## 🗺️ The map

```mermaid
mindmap
  root((Backend Handbook))
    Design Patterns
      Repository
      Factory
      Singleton
      Strategy
      Observer
      Builder
      Adapter
      Decorator
      CQRS
      Circuit Breaker
    Caching
      What a cache is
      Hit, miss, hit rate
      Cache-aside
      TTL
      Eviction and LRU
      Sizing
      Key design
      Write patterns
      Delete, not update
      Stampede
      Avalanche
      Penetration
      CDN and app cache
      Distributed caching
      Hot keys
      Failover and cold start
```

---

## 📚 Pages

| Page | What you'll get | Status |
| ---- | --------------- | :----: |
| [Design Patterns](Design-Patterns) | 10 patterns every backend ends up using, each with the real problem it solves and a diagram | ✅ Published |
| [Caching](Caching) | 16 caching concepts, from hit rate and TTL to stampede, hot keys and failover | ✅ Published |

> More pages will show up in this table as I publish them. Check the sidebar too.

---

## 💬 Feedback

Spotted a mistake, or want a topic covered? [Open an issue](https://github.com/Abdelrahman-7z7/backend-handbook/issues) on the repo.

If it helped you, a ⭐ on the [repo](https://github.com/Abdelrahman-7z7/backend-handbook) is always appreciated.
