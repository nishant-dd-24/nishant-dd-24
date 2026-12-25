# Nishant Dwivedi

Backend and systems engineer focused on Linux isolation, concurrent services, data integrity, and observable infrastructure.

## Selected Systems

| Repository | Stack | Engineering Focus |
| :--- | :--- | :--- |
| [gitbox](https://github.com/nishant-dd-24/gitbox) | Go, Linux (Bubblewrap, seccomp, cgroup v2) | Disposable, verified sandboxes for working on GitHub repos on Linux machines you do not fully trust: rootless namespaces, a seccomp filter checked by hash at run time, an allowlisted host-side proxy, and a broker that keeps the GitHub token out of the sandbox. |
| [lsg](https://github.com/nishant-dd-24/lsg) | Python, SQLite, systemd, GTK 4, curses | Local-first Linux system monitor reading `/proc`, `sysfs`, and an optional least-privilege netlink process-history helper (`CAP_NET_ADMIN`, `CAP_DAC_READ_SEARCH`), backed by 38 unit, integration, and UI test modules. |
| [course-management-api](https://github.com/nishant-dd-24/course-management-api) | Java 21, Spring Boot 4, PostgreSQL, Redis | RBAC-enforced API with Flyway migrations, Caffeine L1 + Redis L2 caching (Pub/Sub invalidation), Bucket4j distributed rate limiting, pessimistic locking (`SELECT ... FOR UPDATE`), and Testcontainers integration tests. |
| [omnibill](https://github.com/nishant-dd-24/omnibill) | PHP 8.4, Laravel 13, PostgreSQL, Redis | Modular multi-tenant SaaS billing API with two layers of tenant isolation (application scopes and PostgreSQL Row-Level Security with separate database roles), verified Stripe webhooks stored once per event, and signed outbound webhooks sent from an outbox table. |

## Engineering Focus

- **Isolation & Security Boundaries:** Linux namespaces, seccomp filtering, cgroup v2 resource limits, least-privilege capabilities, and PostgreSQL Row-Level Security.
- **Data & Concurrency Correctness:** Pessimistic locking, two-level cache invalidation after commit, row-level tenant isolation, and migrations checked against the entity model at startup.
- **Verification Discipline:** Containerized integration tests against real PostgreSQL/Redis instances, static analysis, and explicit threat models and design docs.

## Core Stack

**Languages:** Go, Python, Java, SQL, PHP  
**Data & Infra:** PostgreSQL, Redis, SQLite, Docker, Linux (systemd, namespaces, cgroup v2), Nginx, GitHub Actions
