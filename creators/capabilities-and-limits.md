# What your code can do, and the limits

Both sides of an experience run in a sandbox. Your code can only do what the interfaces in
`openblrq-sdk/wit` allow, and only within the budgets below. The numbers are the plan for launch and
may change before then.

## Server component

Always available: logging, time, entities and declared components, the player list (with
per-experience IDs and display names), kicking, the message channel to your client components, and
timers.

On request in the manifest: `physics` (bodies, colliders, forces, ray casts) and `storage`: one
key-value store shared by all instances of your experience, and one per player. Reads are immediate,
writes are saved within 5 seconds, and each value has a version so instances can avoid overwriting
each other. A player's store is held by one instance at a time and is loaded before `player-joined`.
Keep anything about a player in their own store: it's what lets us export or delete their data when
they ask.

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

Each limit has a default and a ceiling. On the server, you choose the budget for your experience
anywhere between the two, and pay for what your instances use. On the player's side, each player
chooses what client components may use on their device.

| | Server component (default, ceiling) | Client component (default, ceiling) |
|---|---|---|
| Memory | 64 MiB, 256 MiB | 32 MiB, 128 MiB |
| CPU per call | about 50 M instructions, 200 M | about 20 M per frame, 80 M |
| Time per call | 8 ms, 16 ms | 4 ms, 8 ms |
| Entities | 20 000, 100 000 | 5 000 local, 20 000 |
| Messages per player per second | 60 each way, extra ones are dropped | 60 to the server |
| Message size | 16 KiB | 16 KiB |
| Storage | 10 MiB and 10 000 keys, 1 GiB; per player 256 KiB, 4 MiB | none |
| Log lines per second | 200, each up to 1 KiB | 50 |
| Text field values | 1 KiB | |
| Component file size | 32 MiB | 16 MiB |

CPU is measured by instruction count, not time, so the same input costs the same everywhere. On the
server the budget applies to each call into your component: `tick`, each `timer-fired`, and each player
event get their own. Calls into the engine count too, and expensive ones (ray casts, for example) count
for more. The time limit can't go past 16 ms on the server because every player in the instance waits
for the tick.

With `physics`, an instance can have 5 000 bodies and 20 000 colliders, at most 16 on one body, and
make 1 000 ray casts per tick. Raising the body budget raises the collider budget with it, four
colliders per body, up to 20 000 bodies and 80 000 colliders. Collider sizes and ray lengths are
limited to 1 000 m. Convex hulls made from a model (`shape.hull`) aren't available yet and return
`invalid-argument`. Bodies you make fixed count as level geometry: characters stand on them, and
players' clients know about them, so movement stays smooth.

On a client, a UI tree can have 2 000 nodes and be 32 levels deep. Labels and buttons hold up to 1 KiB
of text, text size is 6 to 128 pixels, gap and padding go up to 512 pixels, and widths and heights are
0 to 100 percent of the parent. A client component can have 64 sounds playing at once. The field of
view is 30 to 110 degrees, and `set-tint` takes an emissive strength from 0 to 16. Local entities take
`.glb` models, UI images take `.png` or `.ktx2`, and sounds take `.ogg`; another file from your
release returns `invalid-argument`, and a path that isn't in it returns `unknown-asset`. The `dt`
passed to `frame` is never more than 0.25 seconds, even after a long stall.

## Assets

Review decodes every asset and writes it out again, and players download that copy, not your file.
The pictures, geometry and sound stay the same; metadata doesn't come along. That means PNG text
chunks, Ogg comments, names and extras in glTF files, KTX2 key/value data, most of a font's name
table, and font hinting programs. Anything that fails to decode stops the bundle in the automated
checks.

- PNG images and textures can be at most 4096 × 4096. Animated PNG isn't supported.
- KTX2 textures can be at most 4096 × 4096, with no 3D textures or texture arrays, and uncompressed,
  Basis or Zstandard data. A reviewer looks at each one.
- Models are binary glTF (`.glb`) with everything inside the file: one buffer and PNG images, no
  outside files. They can use the extensions `KHR_materials_unlit`, `KHR_texture_transform` and
  `KHR_materials_emissive_strength`, and have up to 10 000 nodes, 1 000 meshes, 1 000 materials,
  256 textures, 256 animations and 2 000 000 vertices.
- Sounds are Ogg Vorbis, one stream, mono or stereo, up to 48 kHz and 15 minutes. Opus isn't
  accepted yet, because the client can't play it.
- Fonts are a single TrueType or OpenType file. Font collections and WOFF aren't accepted.

## Paying for server time

Your experience's server budget is a setting in the creator dashboard. It doesn't need review, and
changes apply to instances started afterwards. Instances start as players arrive and stop a minute
after the last one leaves, up to the number of instances and the daily spending limit you set.

You pay in Premium for what your instances use: CPU (counted in instructions, as above), memory (your
memory budget for as long as an instance runs) and storage. Every creator gets a free allowance each
month, shared by all your experiences, which covers building, testing and a few small public
instances. It's always used before your Premium. Prices and the size of the allowance will be
published before creators can go live.

If your allowance is used up and your hosting balance runs out, the balance can go below zero for up to
24 hours, so a busy evening doesn't take your game offline. It can go down to 5% of what you've spent
on hosting over the last 30 days, so the limit grows with your experiences.
If you've never paid for hosting, there's no overdraft yet. When the 24 hours are up or the limit is
reached, no new instances start, and players already in a game are never removed because of billing.

While you owe Premium, your free allowance still works, including a new month's allowance. You can't
go into overdraft again until a top-up brings your balance back to zero.

## What players' devices allow

Each release states the memory and CPU per frame its client components need, in the manifest's
`[client]` section. If a player's settings allow less, they're told before joining and can join anyway or change their
settings. If your client component then goes over their limits, it's unloaded for that player. Those
cases never count against your experience.

Players can set memory from 16 to 128 MiB and CPU per frame from 5 M to 80 M. The client also keeps
memory under half of what the computer had free when the client started, and players can't raise the
time limit. A client component that runs past the time limit doesn't count against your experience
either, since that depends on the player's computer.

## When a budget runs out

On the server, the call that went over is stopped, players see a notice, and the instance shuts down.
On a client, your client component is unloaded and the player is told which experience it was. Both
show up in your dashboard with the reason. If it keeps happening we pause new instances and get in
touch.

## WebAssembly features

Components may use the core spec, multi-value, bulk memory, reference types, SIMD (fixed width), tail
calls and extended constant expressions. Threads, shared memory, memory64, multiple memories, relaxed
SIMD, exception handling and GC are refused for now. A bundle that uses them won't pass review.
