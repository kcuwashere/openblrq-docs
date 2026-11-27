# Content and Code Policy

> Draft, not in effect. This hasn't been reviewed by a lawyer yet and will change before launch. The
> company that operates OpenBLRQ, its address and the governing law will be added then.

Version: draft-2026-11-26

This sets out what experiences may contain and how their code may behave. It's what review checks
against. The technical limits are in
[What your code can do](../creators/capabilities-and-limits.md).

## Code

Your components must:

- only use the interfaces in the published WIT packages, and only the capabilities your release was
  granted;
- stay within the limits for their release, under normal play, and not try to detect or game the
  measurement;
- behave the same in review as in production. Code that changes behaviour based on time, player count,
  player names or anything else in order to hide from review is grounds for removing you as a creator.

Your components must not:

- try to escape the sandbox, exploit bugs in our engine or client, or probe what's outside your
  interfaces;
- try to identify players, link their IDs across experiences, or fingerprint their machines;
- mine cryptocurrency or do any other work unrelated to the experience;
- download, decode or run code that wasn't part of the reviewed bundle, including interpreters fed with
  data from your server;
- obfuscate code to hide what it does. Normal optimisation and minification are fine; stripping names
  is fine.

If you find a sandbox escape or a bug that lets code do something it shouldn't, report it under our
[security policy](../security/SECURITY.md). Don't ship it.

## Content

Everything in the [Community Standards](community-standards.md) applies. In addition:

- The listing (name, description, images) has to describe what the experience actually is.
- Your content answers in `openblrq.toml` have to be accurate. If an update adds more intense content,
  update the answers.
- Don't imitate OpenBLRQ's own interface (menus, sign-in, purchase or report screens, notifications), or
  use our name and logo in a way that suggests we made the experience.
- Don't direct players off the platform, ask for contact details or social media handles, or ask for
  payment of any kind.
- Text players can send to each other has to go through our chat filter. Use the host text input for
  it.

## Assets

Assets must be your own or properly licensed for this use. We re-encode every image, model and sound;
the re-encoded version is what players get. Metadata is removed.
