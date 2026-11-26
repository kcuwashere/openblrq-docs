# Working on OpenBLRQ

I'm looking for a few people to build OpenBLRQ with me, in exchange for a share of its revenue.

## What it is

OpenBLRQ is a game platform where independent creators publish multiplayer games, and we run the
servers and the client. Creators write their games as WebAssembly components against a published
interface. Their server code runs on our machines and their client code runs inside our client, both
sandboxed. Every creator is approved by a person, and every version of every game is reviewed and
signed before it can run anywhere.

The stack:

- Rust 1.99, edition 2024
- Bevy 0.20 for the engine, with Rapier 0.36 for 2D and 3D physics
- Lightyear 0.31 over WebTransport (QUIC) for networking
- Wasmtime 51 with the component model and WASI 0.2 for creator code
- axum, Tokio and PostgreSQL 18 for the platform, with passkeys for sign-in

It grows out of BLRQ, a multiplayer game I've been running for a while, which already uses Bevy,
Lightyear and Rapier in production.

## Where it is now

Early. The architecture, the security model and the roadmap are written down. The workspace builds,
version 0.1.0 of the WIT interface is public in
[openblrq-sdk](https://github.com/kcuwashere/openblrq-sdk), and the static checker for creator
components works. Nothing is playable yet. The next milestone is a native client talking to a game host
over QUIC, with server-authoritative Rapier physics and predicted movement.

If you want to shape how something like this is built from the start, this is the right time. If you
want something that already runs, it isn't.

## Roles

### Engine and networking

Bevy plugins shared by the client and the headless game host. Rapier
replication, prediction and rollback over Lightyear. Dynamic replicated components declared by
creators. You should have shipped or seriously prototyped something networked in Bevy or a similar
ECS.

### WASM runtime and security

The Wasmtime embedding: linkers per world, fuel and epoch budgets,
resource limits, an empty virtualised WASI, and the checks that run on every component at review and at
load. Then the Linux sandbox around game host processes (systemd, seccomp, Landlock). You should know
the component model, or Wasmtime internals, or Linux sandboxing well, and ideally more than one of them.

### Backend and infrastructure

The platform API in axum, accounts with passkeys, the creator and review
workflow, the signer for release records, the fleet that starts game hosts, and deploys. Postgres with
sqlx. You should have run a Rust or similar backend in production.

### Trust and safety

Turning the draft policies into working processes: creator approval, game review,
reports, moderation, appeals, and what we're legally required to do. This one isn't a programming role.
Experience moderating a game, a platform or a large community matters more than anything else here.

## What you get

A written revenue share, agreed and signed before you start. The platform doesn't make any money yet and
may not for a long time, so be clear with yourself about that. There's no salary and no equity right now.
When there's a company, the agreements move over to it on the same terms.

You also get real ownership of a part of the system, your name in the credits, and a say in the
decisions that affect your area.

## What I expect

- You're 18 or over.
- You sign an NDA and an IP assignment before getting access to the private code. The platform is
  closed source, and the work has to belong to the project so it can be licensed and run as a
  business. The public SDK and docs stay public.
- You can give it a steady few hours a week, and you tell me early when you can't. Consistency matters
  more than volume.
- You write things down. Decisions go into the docs, and changes come with a short explanation.
- Everything goes through review. That includes mine.
- Security comes first. If you find a hole, you report it privately, even when it's in your own code.
- Anything public (docs, release notes, posts) is written plainly and accurately, with no hype.

## How to apply

Email admin@blrq.io with the subject "Collaborate: <role>". Include:

- which role, and why that one;
- two or three things you've built that are relevant, with links if they're public;
- roughly how many hours a week you can give, and your time zone;
- how you'd want to be contacted (email, Discord, or something else).

No CV needed. I read every application and reply to all of them, though it may take a week. If it
looks like a fit, we'll have a call. After the agreements are signed, you'll start with one small,
real task in your area, so we can both see how working together goes before you commit more time.
