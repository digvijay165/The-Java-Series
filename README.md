<p align="center">
  <img src="assets/banner.svg" alt="The Java Series" width="100%">
</p>

<p align="center">
  <a href="https://github.com/digvijay165/the-java-series/actions/workflows/mini-redis.yml"><img src="https://github.com/digvijay165/the-java-series/actions/workflows/mini-redis.yml/badge.svg" alt="mini-redis build"></a>
  <img src="https://img.shields.io/badge/Java-21-E76F00?logo=openjdk&logoColor=white" alt="Java 21">
  <img src="https://img.shields.io/badge/frameworks-none-5382A1" alt="No frameworks">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license">
</p>

<p align="center">
  <b>Systems built from scratch in plain Java</b>, to learn how the tools I use every day work inside.<br>
  No frameworks: just the JDK, sockets, files and threads. Every project has tests and real benchmark numbers.
</p>

<p align="center">
  <a href="#-projects">Projects</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-more-series">More series</a>
</p>

---

## 📂 Projects

### 01 · [mini-redis](mini-redis): a Redis-compatible key-value server

- **Speaks RESP**, so `redis-cli` and Redis client libraries just work
- **One NIO event-loop thread**, like Redis: atomic commands, no locks
- **39 commands** for strings, lists, counters, expiry and server info
- **Key expiry**, lazy and active (Redis's random-sampling algorithm)
- **Crash-safe append-only file** with recovery and compaction
- **68 JUnit tests**, including real TCP clients at the same time

```text
$ redis-cli -p 6379
127.0.0.1:6379> SET session abc123 EX 3600
OK
127.0.0.1:6379> RPUSH langs Java C++ Python
(integer) 3
127.0.0.1:6379> LRANGE langs 0 -1
1) "Java"
2) "C++"
3) "Python"
```

**Benchmarks** (50 clients, 200,000 requests, same machine):

| Command | One request at a time | Pipelined (16) |
|---|--:|--:|
| `PING` | 52,698 req/s | **533,699 req/s** |
| `GET` | 43,673 req/s | **371,275 req/s** |
| `SET` | 33,193 req/s | **320,229 req/s** |

[Read how it works →](mini-redis)

## 🗺️ Roadmap

| Status | Project | What it will do |
|:-:|---|---|
| ✅ | **mini-redis** | Redis-compatible server with persistence and expiry |
| 🔜 | **HTTP server** | Raw sockets, a thread pool, keep-alive and routing |
| 🔜 | **Matching engine** | A stock-exchange order book with price-time priority |
| 🔜 | **SQL database** | A parser, disk pages and a B+ tree index |
| 🔜 | **Interpreter** | A small programming language, end to end |
| 🔜 | **Git clone** | Content-addressed storage and merges |
| 🔜 | **Raft consensus** | Several nodes with a fault simulator |

## 🚀 Quick start

Each project is its own Maven build. You need Java 21 or newer and Maven.

```bash
git clone https://github.com/digvijay165/the-java-series.git
cd the-java-series/mini-redis
mvn verify
java -jar target/mini-redis.jar
```

Each project's README explains how it works, what it supports and how it was tested.

## 📚 More series

| | Series | What's inside |
|---|---|---|
| 🐍 | [The Python Series](https://github.com/digvijay165/The-Python-Series) | Nine projects: basics, Tkinter, PostgreSQL, Flask, Django REST, scraping, OpenCV, Selenium, sockets |
| ⚙️ | [The C++ Series](https://github.com/digvijay165/the-cpp-series) | 24 programs from ten assignments: loops to classes, files and the STL |
| ☕ | **The Java Series** | You are here |

---

<p align="center">
  Made by <a href="https://github.com/digvijay165"><b>Digvijay Singh</b></a> · B.Tech AI &amp; Data Science · <a href="LICENSE">MIT License</a><br>
  <sub>If this helped you, a ⭐ is always appreciated.</sub>
</p>
