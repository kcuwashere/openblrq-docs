# The manifest

Every bundle has an `openblrq.toml` at its root. The reference parser is the `openblrq-manifest` crate
in openblrq-sdk; if this page and the crate disagree, the crate is right and this page is a bug.

```toml
# Top-level keys have to come before the first [table].
capabilities = ["physics", "storage"]

[experience]
id = "tower-run"          # 3 to 40 characters: lowercase letters, digits, hyphens
version = "1.2.0"         # semver; must be higher than every published version
name = "Tower Run"        # up to 50 characters
dimension = "3d"          # "2d" or "3d"; fixed for the life of the experience
tick_rate = 60            # server ticks per second, 20 to 60

[interface]
server = "0.1.0"          # WIT package version your server component targets
client = "0.1.0"          # leave out if you have no client components

[players]
max = 16                  # 1 to 100

[content]
violence = "mild"         # none, mild, moderate, strong
fear = "none"
language = "none"
player_text = true        # can players type text other players see?
player_creations = false  # can players build things other players see?

[components.health]
fields = { current = "integer", max = "integer" }

[components.flag]
fields = { team = "integer", carrier = "target" }
replicated = true

[input.actions.jump]
kind = "button"
default = ["key:Space", "pad:South"]

[input.actions.move]
kind = "axis"
default = ["keys:WASD", "pad:LeftStick"]

[client]
memory_mib = 48
fuel_per_frame = 30000000
```

## Components

Declared components are how your server shares state with clients. Field types are `boolean`,
`integer`, `number`, `point2`, `point3`, `rotation`, `tint`, `text`, `blob`, `target` (an entity) and
`asset-ref`. Up to 256 components, each with up to 32 fields. Set `replicated = false` for state that
only the server needs.

## Input actions

Client components never see raw keys. They see the actions you declare here, and players can rebind
them. `Esc` and the controller's menu button always open the OpenBLRQ menu and can't be bound.

## Client requirements

`[client]` says what your client components need on the player's device: memory per component in MiB
(at most 128) and work per frame (at most 80 000 000). Leave it out to use the defaults. Players whose
settings allow less are told before they join. Review checks that your components stay close to what
you state here.

Server budgets aren't set in the manifest. They're a setting in the creator dashboard, paid for as
your instances run. Defaults and ceilings for both are on [the limits page](capabilities-and-limits.md).

## Files

`obq` fills in the `[files]` table when it builds the bundle, with each file's BLAKE3 hash and size.
Don't edit it by hand.
