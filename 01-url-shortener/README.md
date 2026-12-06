# URL Shortener (HLD)

A URL shortener like bit.ly. You send a long URL and get a short one back. Opening the short URL redirects you to the original.

## 1. Requirements

### Functional

| ID | Requirement | Scope |
|---|---|---|
| FR-01 | Create a short link from a valid URL. If no alias is given, generate a unique short code. | v1 |
| FR-02 | Custom alias, e.g. `my-shop`. Reject it if it's already taken. | v1 |
| FR-03 | Opening a short link redirects to the original URL. Unknown code returns `404`. | v1 |
| FR-04 | Link expiry: the link stops redirecting after its expiry date. | out of scope |
| FR-05 | Click count per link. Repeat clicks from the same visitor count too. | v2 |

### Non-functional

| ID | What | Target (v1) |
|---|---|---|
| NFR-01 | Redirect latency | p99 < 100 ms |
| NFR-02 | Availability | 99.9% per month |
| NFR-03 | Capacity | 100M new URLs/month, read:write = 100:1 |
| NFR-04 | Create latency | p99 < 500 ms |
| NFR-05 | HTTPS | All traffic over HTTPS. Plain HTTP gets redirected or rejected. |

Latency is measured on the server, from request in to response out.

## 2. Capacity Estimation

Assumptions: 100M new URLs per month, 100 reads for every write, ~500 bytes per link, links kept for 5 years and never deleted. 1 month ≈ 2.6M seconds. Averages only, no peaks.

### Requests per second

```
writes = 100M / 2.6M sec   ≈ 40 /s
reads  = 40 × 100          ≈ 4,000 /s
```

### Storage

```
per month = 100M × 500 B   = 50 GB
5 years   = 50 GB × 60     = 3 TB
links     = 100M × 60      = 6B
```

### Bandwidth

```
in  = 40 × 500 B           = 20 KB/s
out = 4,000 × 500 B        = 2 MB/s
```

### Summary

| | |
|---|---|
| Writes | ~40/s |
| Reads | ~4,000/s |
| Storage | 50 GB/month, 3 TB in 5 years |
| Bandwidth | 20 KB/s in, 2 MB/s out |

## 3. High-Level Design

![HLD diagram](diagrams/hld.png)

### Components

1. **Client:** creates links and opens short links.
2. **Load balancer (nginx):** the single entry point. Spreads requests across the app servers and stops sending traffic to a server that's down (NFR-02).
3. **App servers:** validation, code generation, lookups and redirects. They're stateless, so we can add or remove servers as load changes.
4. **Cache (Redis):** keeps the most opened links in memory so redirects are fast and don't hit the database.
5. **Database (PostgreSQL):** stores every short code and its original URL. It's the source of truth. A replica keeps a synced copy and takes over if it goes down.

## 4. Key Decisions

### 4.1 Short code generation (hash vs counter vs pre-generated keys)

Random 7-character Base62 code. If the user gives a custom alias, the alias is the code.

### 4.2 SQL or NoSQL

SQL (PostgreSQL). In v2 we have user accounts that own links, so the data is relational.

### 4.3 Caching and eviction policy

1. Cache-aside: on a redirect, check Redis first. On a miss, read from the database and put the link in Redis with a TTL.
2. Invalidation: links don't change in v1, so the TTL is enough. If a link gets deleted or changed later, delete its key from Redis.
3. Eviction: when Redis is full, it removes the least recently used link (LRU).

### 4.4 Single point of failure

The database and the load balancer each run as one instance, so if either one goes down the whole service is down. The app servers aren't a problem because there are several of them, and losing the cache only makes redirects slower since they fall back to the database.

How to remove it:

1. **Database:** add a replica that stays in sync with the primary. If the primary fails, the replica gets promoted (automatic failover).
2. **Load balancer:** run two nginx instances, one active and one standby, sharing one floating IP. If the active one fails, the standby takes over the IP.

Trade-offs:

1. More servers that sit idle most of the time.
2. With async replication, a failover can lose the last few writes. Sync replication avoids that but makes every create a bit slower.
