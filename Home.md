# Custom HTTP/1.1 Server

Welcome to the documentation for **Custom-Http-Server** — a lightweight, non-blocking HTTP/1.1 server built from scratch in **Java 21** without external frameworks or libraries (such as Netty, Jetty, or Tomcat).

The goal of this project is to demonstrate how low-level networking, event-driven I/O, virtual threads, memory pooling, and HTTP/1.1 protocol handling work under the hood.

## Core Capabilities

- **Non-blocking I/O:** Built on `ServerSocketChannel` and `Selector` event loops.
- **Java 21 Virtual Threads:** Handles concurrent request execution efficiently without the overhead of traditional platform thread pools.
- **HTTP/1.1 Keep-Alive:** Supports persistent TCP connection reuse across multiple requests.
- **Direct Buffer Pooling:** Reuses direct `ByteBuffer` instances via `BufferPool` to reduce allocation and garbage collection pressure.
- **Connection Timeout Management:** Cleans up idle connections to prevent resource leaks.
- **Modular Routing:** Supports HTTP method-based routing without large `switch-case` blocks.

## Documentation Pages

- [Architecture](Architecture) — Package structure, event loop workflow, concurrency model, and memory management.

## Links

- **Repository:** [kuanov007/Custom-Http-Server](https://github.com/kuanov007/Custom-Http-Server)
- **Author:** Azamat Kuanov ([azamatkuanov.uz](https://azamatkuanov.uz))