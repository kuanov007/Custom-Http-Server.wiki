# Architecture

This page describes the internal design, package layout, and request lifecycle of **Custom-Http-Server**.

## Package Structure

All source code lives under `uz.azamatkuanov.httpserver` and is organized by responsibility:

- **`core`** — Server bootstrapping, `Selector`-based event loop, connection lifecycle, `BufferPool`, and connection timeout management.
- **`http`** — Raw `ByteBuffer` reading/EOF handling, HTTP/1.1 request parsing, response formatting, and `Keep-Alive` header handling.
- **`routing`** — HTTP method and path routing mechanism designed to avoid monolithic `switch-case` dispatching.

## Request Lifecycle

```text
Client Connection
   │
   ▼
ServerSocketChannel (OP_ACCEPT)
   │
   ▼
Selector Event Loop (OP_READ)
   │
   ├──► Acquire direct ByteBuffer from BufferPool
   ├──► Read bytes & handle EOF
   ▼
Virtual Thread (Java 21)
   │
   ├──► Parse HTTP/1.1 Request
   ├──► Match Route (Method + Path)
   ├──► Build HTTP/1.1 Response
   └──► Write Response & Release Buffer to BufferPool
   │
   ▼
Keep-Alive?
   ├── Yes ──► Keep SocketChannel registered for next request (monitored by Timeout Manager)
   └── No  ──► Close SocketChannel