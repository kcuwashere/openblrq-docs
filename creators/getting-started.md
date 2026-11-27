# Getting started

The platform isn't accepting creators yet. This page describes how it will work, so you can start
building locally now.

## What an experience is

An experience is a game on OpenBLRQ. Each version of it is a bundle:

- `openblrq.toml`, the manifest, which names the experience and declares what it needs;
- one server component, `server.wasm`, which we run on our servers;
- optional client components in `client/`, which our client downloads and runs on players' machines;
- assets in `assets/`: models, textures, sounds and fonts.

Your server component is authoritative. It decides what happens; client components handle
presentation, local effects, UI and input. Both are WebAssembly components built against the WIT
interfaces in [openblrq-sdk](https://github.com/kcuwashere/openblrq-sdk).

## Building one

Rust is supported first, through the `openblrq` crate. Any language that can produce a WebAssembly
component for the `openblrq:engine` worlds should work, but we only test Rust for now.

```sh
git clone https://github.com/kcuwashere/openblrq-sdk
cd openblrq-sdk/examples/hello-server
cargo build --release --target wasm32-wasip2
cargo run -p obq --manifest-path ../../Cargo.toml -- check .
```

A local development server, so you can play your experience before publishing, will ship with `obq`
before the platform opens.

## Becoming a creator

When applications open you'll need:

- an OpenBLRQ account at least 14 days old, with a verified email and a passkey;
- to be 18 or older, and to pass an identity check, which an admin does by hand during the closed
  alpha;
- to accept the [Creator Agreement](../policies/creator-agreement.md) and the
  [Content and Code Policy](../policies/content-and-code-policy.md).

A member of staff reviews every application. If it's approved you can upload bundles for review. If
it isn't, we'll tell you why, and you can apply again after 30 days. The details are in
[Applying and publishing](publishing.md).

## Publishing

`obq publish --upload` signs your bundle with your creator key and uploads it
([Applying and publishing](publishing.md) has the steps). Nothing you upload can run on OpenBLRQ until
our staff have reviewed it and we've signed it. That applies to every version, including small fixes.
See [How review works](review.md).
