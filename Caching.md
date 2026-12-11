# Caching

## Concepts you need to learn about caching

Caching for some people is the idea behind keeping copies on another database which could be Upstash or Redis or KV in Cloudflare, but this is just the main idea; we have a lot more than this to understand, so your caching system wouldn't be the bottleneck for your system.

Imagine the Amazon system. They have millions if not billions of products, and every user wants to get a product, that means approximately a million hits to your DB per second, while it can only handle 5K requests/s. Here is where caching starts to be useful.

```mermaid
flowchart LR
    U(["Millions of users"]) -->|"~1M reads/s"| C["Cache<br/>answers the repeated questions"]
    C -->|"only the misses"| DB[("Database<br/>handles ~5K requests/s")]
```

Two questions that you may be concerned about:

1. What happens when the copy is **wrong**?
2. What happens when the copy is **missing**?

We'll answer the first one with TTL and *DELETE, don't update*, and the second one with cache-aside, stampede and penetration.

Let's go through all the caching concepts one by one:

---

### 1. What a cache is

It is basically a copy of the data kept somewhere faster than our database. Our database is still the source of truth, but the cache is just a copy in memory. So we don't have to ask the database over and over again for the same questions, like in our example for Amazon, all the users ask for the same list of products, this is a kind of repeated question that we don't want to go to the database for every time someone asks the same question.

```mermaid
flowchart LR
    A["App"] -->|"asks first"| C[("Cache<br/>copy in memory, fast")]
    A -.->|"only when needed"| DB[("Database<br/>source of truth")]
```

---

### 2. Hit, miss, and hit rate

- **Hit:** when the page that we asked for is in the cache.
- **Miss:** when the page that we asked for is not in the cache and we have to ask the database for it.
- **Hit rate:** the share of reads that are hits. It is the number that matters most, meaning at a 90% hit rate 1 read in 10 attempts reaches the database. So, for example, 10K reads a second turn into 1K. So the database that can only handle 5K can easily handle the 1K and the rest 9K gets handled by the cache.

```mermaid
flowchart LR
    R(["10K reads/s"]) --> C{"Cache"}
    C -->|"90% hit: 9K/s"| H["Served from the cache"]
    C -->|"10% miss: 1K/s"| DB[("Database<br/>can handle 5K/s")]
```

> [!NOTE]
> If you have 1 million products you don't have to copy them all to the cache, only the popular products can be copied there and the rest can stay on the database, it wouldn't harm at all because they barely get called.

---

### 3. Cache-aside

The best-known way of wiring the cache, which is in this order:

1. The app checks the cache first.
2. If the data is found, that is a "hit".
3. If the data is not found, that is a "miss" and we check the database.
4. The newly fetched data from the database gets a copy in the cache.

Basically the cache never talks to the database. And that means that the cache gets filled only with what someone actually asked for. So the app handles everything from its side.

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB as Database
    App->>Cache: 1. check the cache
    alt Hit
        Cache-->>App: data found
    else Miss
        Cache-->>App: not found
        App->>DB: 2. ask the database
        DB-->>App: data
        App->>Cache: 3. store a copy
    end
```

---

### 4. TTL

TTL stands for (**time-to-live**):

Meaning everything stored in the cache gets an expiry time, so after a certain time passes it gets deleted, so the next request will be a miss and it will go to the database and fetch the fresh value.

| TTL | Meaning |
| --- | ------- |
| **Short TTL** | Fresher data but more misses |
| **Long TTL** | Fewer misses but staler data |

**e.g.:** for a product description 5 minutes is fine, but for the stock count it is not, here is where the strategies of TTL come into play.

```mermaid
flowchart LR
    S["Stored with a TTL"] --> E["TTL passes, entry is deleted"]
    E --> M["Next request is a miss"]
    M --> D[("Database returns the fresh value")]
    D --> S
```

---

### 5. Eviction and LRU

Sooner or later the cache will be full and new data is coming through, so something has to get kicked out to make some room for the newcomers and that is called "**eviction**".

The usual rule is **LRU**, least recently used, meaning the data that has not been used for the longest time gets kicked out to free space.

```mermaid
flowchart LR
    F["Cache is full"] --> N["New data arrives"]
    N --> L["Evict the least recently used"]
    L --> S["Room for the new data"]
```

---

### 6. Sizing

It is simply a multiplication, so for example a 100K catalog with each item 2 kB means 200 MB, and 1 million of them is 2 GB, which can fit on one machine, which is great to know before you do clustering, and also sizing your cache separately per type of request.

| Items | Size of each | Total |
| ----- | :----------: | ----- |
| 100K | 2 kB | 200 MB |
| 1 million | 2 kB | 2 GB |

---

### 7. Key design

The cache doesn't just store every new piece of data arbitrarily, it actually uses a key built from the type and its number, for example we stored `product:42`, but you must keep one question in mind, **(what can change the answer of the product)**, like different prices based on the region, so a user in Saudi Arabia gets the price in SAR, a user in Turkey gets the price in TRY, which means we can't just say `product:42`, we need the currency too `product:42:TRY`, that means we have different prices per one product and so on.

**VERSIONING:** one more thing that is super useful, when the versioning of the API changes the response we can also add the version to the key design, e.g. `product:v2:42:TRY`.

| Key | What it covers |
| --- | -------------- |
| `product:42` | the product only |
| `product:42:TRY` | the product + the currency |
| `product:v2:42:TRY` | the product + the currency + the API version |

```mermaid
flowchart LR
    R["Request<br/>product 42, user in Turkey, API v2"] --> K["Key = product:v2:42:TRY"]
    K --> C[("Cache")]
```

---

### 8. Write patterns

It has different usages and you can design based on what you are aiming for in your application and how important the data is:

**1. Write-back:** which means we write to the cache first and later we save to the database through batches, and that is for fast writing, but also consider that the cache might die before writing to the database, that would become a huge problem for us if the lost data is someone's order.

```mermaid
flowchart LR
    A["App"] -->|"1. write"| C["Cache"]
    C -.->|"2. later, in batches"| DB[("Database")]
    C -.- X["Risk: if the cache dies before step 2,<br/>the data is lost"]
```

**2. Write-through:** this is a safer version of the write-back, meaning we write to the cache and the database at the same time, but that means we pay for writing twice, so writes are slower. But besides that, the cache is always fresh.

```mermaid
flowchart LR
    A["App"] -->|"write"| C["Cache<br/>always fresh"]
    A -->|"write, at the same time"| DB[("Database")]
```

**3. Write-around:** this one aims at writing to the database and leaving the cache alone, so the data inside stays stale till the TTL expires or someone removes it.

```mermaid
flowchart LR
    A["App"] -->|"write"| DB[("Database")]
    A -.->|"cache is left alone"| C["Cache<br/>stale until the TTL expires<br/>or someone removes the key"]
```

---

### 9. DELETE, don't update

We can think that updates sound good, but let's imagine this: two updates came at the same time. So a price change for one product is `product:42:100 TRY` and the second is `product:42:120 TRY`, so we would land on 120 TRY if they came in that order (100 first, then 120), but what if 120 came before 100, that means we land on the wrong price. But if both writes delete the key the order doesn't matter at this point, the key is gone and the latest price comes from the database.

> **e.g.:** Facebook does this in its caching system. They said "deletes are idempotent, which means deleting twice is the same as doing it once."

```mermaid
flowchart LR
    subgraph UP["Update the cache"]
        direction LR
        U1["120 arrives first"] --> U2["100 arrives later"] --> U3["Cache shows 100<br/>wrong price"]
    end
    subgraph DEL["Delete the key"]
        direction LR
        D1["Both writes delete the key"] --> D2["Key is gone, order doesn't matter"] --> D3["Next read gets the latest<br/>price from the database"]
    end
```

---

### 10. Stampede

To understand it clearly, we can think about this example: one page takes 20K req/s and at that time the cache data got expired, the whole 20K req will be a "miss" so the database might go down under that heavy load. So the usual fix is to have one request rebuild that page and take the lock, so the rest of the requests either wait for a bit or get the old copy. (20K queries become one).

> Facebook called that "leases": peak database queries on those keys. 17K req/s turned into 1.3K req/s.

```mermaid
flowchart LR
    subgraph BAD["Without protection"]
        direction LR
        R1(["20K req/s"]) -->|"key expired, all miss"| D1[("Database<br/>overloaded")]
    end
    subgraph GOOD["With a lock or lease"]
        direction LR
        R2(["20K req/s"]) --> L{"One request<br/>takes the lock"}
        L -->|"rebuilds the page"| D2[("Database")]
        L -->|"the rest wait<br/>or get the old copy"| O["Served without the database"]
    end
```

---

### 11. Avalanche

Let's say we have 100K keys and their TTL set to 1 hour, and they all got expired at the same second, and the database gets hit with all 100K keys at the same second.

So the solution is easy, we just add some randomness (jitter) to the TTL of each key, plus or minus 10%, so that will allow the data to expire in different seconds which will spread the "misses" into multiple requests over a longer period.

```mermaid
flowchart LR
    subgraph BAD["Same TTL for all"]
        direction LR
        K1["100K keys<br/>TTL = 1 hour"] -->|"all expire in the same second"| D1[("Database<br/>hit by 100K at once")]
    end
    subgraph GOOD["TTL with randomness"]
        direction LR
        K2["100K keys<br/>TTL = 1 hour ± 10%"] -->|"expire at different seconds"| D2[("Database<br/>load spread over time")]
    end
```

---

### 12. Penetration

The idea behind it is handling the keys that don't exist at all, so if someone asks for arbitrary product numbers that don't exist, all are marked as a "miss" and now all of them hit the database, and since there is nothing to be cached the next one will miss again, so an attacker can push all that to the database to tear it down.

One way to fix that is storing the empty answer too for a short TTL, and for a lot of random IDs we use a **Bloom filter** which is a small structure that can tell you a key definitely doesn't exist before you even hit the database. (It can sometimes say a key might exist when it doesn't, but it never says a key doesn't exist when it does.)

```mermaid
flowchart LR
    A(["Random IDs<br/>that don't exist"]) --> B{"Bloom filter"}
    B -->|"definitely doesn't exist"| X["Rejected, no database call"]
    B -->|"might exist"| C{"Cache"}
    C -->|"hit<br/>an empty answer is cached too, short TTL"| R["Served from the cache"]
    C -->|"miss"| DB[("Database")]
```

---

### 13. Layers: CDN and app cache

Normally the browser or app has a copy of the page before the cache ever sees the request, and between the browser and us there is often a CDN, which is a network of servers spread around the world that keeps copies close to the user, and then there is our cache and then the database which keeps the source of truth data there.

```mermaid
flowchart LR
    U(["User"]) --> B["Browser or app copy"]
    B --> CDN["CDN<br/>servers spread around the world"]
    CDN --> AC["App cache"]
    AC --> DB[("Database<br/>source of truth")]
```

A CDN is great for data that is the same for everyone else, like product photos and descriptions. The prices change, but mostly the pictures stay the same for a long period of time. So most applications use both CDN and app caching for this kind of thing, which in turn may reduce how often images are loaded from the storage bucket.

---

### 14. Distributed caching

Eventually one cache machine is not enough, so we might introduce several machines to handle the rest of the cache copies.

The obvious solution is to hash the key and take its mod. But that introduces an issue: with mod, going from 4 to 5 machines moves about 80% of the keys to a different machine, so the cache is suddenly mostly empty. So consistent hashing fixes this: the machines sit on a ring and each key goes to the next machine on the ring, so adding a new fifth machine would only move 20% of the keys, the ones the new machine takes over.

| Approach | Keys that move when a fifth machine is added |
| -------- | -------------------------------------------- |
| Hash, then mod | about 80% |
| Consistent hashing | about 20% (only the ones the new machine takes over) |

```mermaid
flowchart LR
    M1(("Machine 1")) --> M2(("Machine 2")) --> M3(("Machine 3")) --> M4(("Machine 4")) --> M5(("Machine 5<br/>new")) --> M1
    K["Each key goes to the<br/>next machine on the ring"] -.-> M1
```

---

### 15. Hot keys

Now we have several machines that handle the cache copies and the reads are going on across them and each key sits on one machine, now what if we have one key that has 5X more reads/s than the other keys, which means one machine would die because of that key. Therefore, to solve such a problem, we can replicate the hot keys, which is basically the idea of keeping multiple copies of the same key on several machines, and a machine is picked at random, that would reduce the load on a single machine for that hot key.

> [!NOTE]
> You need to use it wisely because if we used it for all keys you will run out of storage and writes will be costly (every copy has to be updated or deleted), so we only use it for the highly requested keys.

```mermaid
flowchart LR
    subgraph BAD["One copy of the hot key"]
        direction LR
        R1(["Reads<br/>5X more than other keys"]) --> A1["Machine A<br/>overloaded"]
    end
    subgraph GOOD["Copies on several machines"]
        direction LR
        R2(["Reads"]) -->|"picked at random"| A2["Machine A"]
        R2 --> B2["Machine B"]
        R2 --> C2["Machine C"]
    end
```

---

### 16. Failover and cold start

At some point one cache machine might die, so we use a replica, a second machine with the same data that will immediately take over from the primary machine when it dies and switch back to the primary when it is back.

But sometimes the primary machine starts empty, that is a "**Cold Start**". We have two ways to solve this before sending the traffic:

1. Warming the cache machine up by sending copies of the most popular keys to it.
2. Letting the traffic get through slowly, so the app should still work but a lot slower since the main database has all the data there and each call is a miss (which also protects the database from a flood of misses at once).

```mermaid
flowchart TD
    A["Primary dies"] --> B["Replica takes over immediately"]
    B --> C["Primary is back, switch back"]
    C --> D{"Primary starts empty<br/>Cold Start"}
    D -->|"1. Warm it up"| E["Copy the most popular keys to it"]
    D -->|"2. Let traffic in slowly"| F["Slower at first, every call is a miss<br/>and the database has all the data"]
    E --> G["Normal traffic"]
    F --> G
```
