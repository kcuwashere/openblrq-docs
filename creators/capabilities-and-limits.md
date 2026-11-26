# What your code can do, and the limits

Both sides of an experience run in a sandbox. Your code can only do what the interfaces in
`openblrq-sdk/wit` allow, and only within the budgets below. The numbers are the plan for launch and
may change before then.

## Server component

Always available: logging, time, entities and declared components, the player list (with
per-experience IDs and display names), kicking, the message channel to your client components, and
timers.

On request in the manifest: `physics` (bodies, colliders, forces, ray casts) and `storage` (a
key-value store shared by all instances of your experience).

## Client component

Always available: logging, time, reading the replicated scene, local entities from your own assets,
tinting materials, your declared input actions and the pointer while your experience has focus, the
camera, declarative UI, sounds from your own assets, and the message channel to your server.

## What neither side gets

Files, outbound network connections, other experiences, the player's account ID, email, IP address or
location, the clipboard, raw keyboard input, the GPU directly, custom shaders, and anything drawn by
OpenBLRQ itself (menus, chat, reporting, notifications). Your UI is always drawn below ours.

If you build with Rust's standard library, functions like `std::fs::read` still compile. They return an
error at runtime.

## Budgets

| | Server component | Client component |
|---|---|---|
| Memory | 64 MiB (up to 256 MiB on request) | 32 MiB (up to 128 MiB) |
| CPU per tick or frame | about 50 M instructions (up to 200 M) | about 20 M (up to 80 M) |
| Time per call | 8 ms | 4 ms |
| Entities | 20 000 | 5 000 local |
| Messages per player per second | 60 each way | 60 to the server |
| Message size | 16 KiB | 16 KiB |
| Storage | 10 MiB and 10 000 keys (up to 1 GiB) | none |
| Log lines per second | 200 | 50 |
| Component file size | 32 MiB | 16 MiB |

CPU is measured by instruction count, not time, so the same input costs the same everywhere. Calls into
the engine count too, and expensive ones (ray casts, for example) count for more.

## When a budget runs out

On the server, the call that went over is stopped, players see a notice, and the instance shuts down.
On a client, your client component is unloaded and the player is told which experience it was. Both
show up in your dashboard with the reason. If it keeps happening we pause new instances and get in
touch.

## WebAssembly features

Components may use the core spec, multi-value, bulk memory, reference types, SIMD (fixed width), tail
calls and extended constant expressions. Threads, shared memory, memory64, multiple memories, relaxed
SIMD, exception handling and GC are refused for now. A bundle that uses them won't pass review.
