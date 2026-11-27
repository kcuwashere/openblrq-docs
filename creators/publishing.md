# Applying and publishing

The platform isn't open to creators yet. This is how applying and uploading will work, and the tools
for it are already in `obq`.

## Applying

Apply from the creator dashboard, which is linked from your account page. You can apply once your
account:

- is at least 14 days old and has a verified email;
- has a passkey (two-step codes from an app aren't enough for creators);
- belongs to someone 18 or older, going by the birth month you gave at sign-up;
- has no active suspension.

The form asks for your legal name and country, an email for notices about your experiences, what you
plan to build, and up to five links to earlier work. You also accept the
[Creator Agreement](../policies/creator-agreement.md) and the
[Content and Code Policy](../policies/content-and-code-policy.md).

While the platform is in closed alpha, an admin checks your identity by hand. We record what was
checked, not copies of your documents. The admin then approves the application, rejects it with a
reason, or asks you for more information. If they ask for more, you update the same application from
the dashboard and send it again. After a rejection you can apply again in 30 days. We mail the
decision to the notice address you gave.

## Your creator key

Every bundle you upload is signed with your creator key. It shows that the bundle came from you, and
nothing else: no bundle runs until we've reviewed it and signed it ourselves.

```sh
obq keys new     # makes ~/.config/openblrq/creator.key and prints the public half
obq keys show    # prints the public half again
```

Paste the public half, the line starting with `ed25519:`, into the dashboard and confirm with your
passkey. We mail your account address whenever a key is added. You can have up to 10 keys, and revoke
any of them from the dashboard. A revoked key can't sign new uploads; versions it already signed stay
as they are.

Keep `creator.key` private and backed up. Anyone who has it and your session can upload as you.

## Experiences

Create an experience in the dashboard before its first upload. Its slug has to match
`experience.id` in your `openblrq.toml`, and its dimension (2D or 3D) has to match
`experience.dimension`. Both can change until the first upload and are fixed after that. The name,
description and age rating can change at any time.

A creator can have 3 experiences to begin with. More come with the trusted tier, after 3 approved
releases and 90 days without a strike.

## Uploading

Sign in once on each computer you upload from. `obq login` prints a short code and opens a page
where you confirm it with your passkey:

```sh
obq login --api <platform address>
```

You can set `OPENBLRQ_API` instead of passing `--api`. The session is kept in
`~/.config/openblrq/credentials.json`, and `obq logout` ends it. You can also end it from the list of
sessions on your account page.

Then build the bundle and publish it:

```sh
obq build --server target/wasm32-wasip2/release/my_game.wasm --assets assets --out dist
obq publish dist --upload
```

`obq publish` checks every file against the manifest, signs the bundle, and uploads only the files we
don't have yet. Files are stored by their hash, so a new version only sends what changed. If the
upload stops halfway, run the same command again and it continues. When everything has arrived the
bundle goes into review, and you can follow it on the experience's page in the dashboard.

Each upload must have a higher `experience.version` than every version you've already sent, including
ones that were rejected. To fix something in a version under review, raise the version and upload
again.

## When an upload is refused

`obq` prints the reason. These are the ones you're most likely to see:

| Code | What it means |
|---|---|
| `manifest_invalid` | The manifest breaks a rule. The message names the field. |
| `not_found` | You have no experience with this `experience.id`. Create it in the dashboard first. |
| `experience_mismatch` | The manifest's dimension differs from the experience's. |
| `unknown_creator_key` | The bundle is signed with a key that isn't registered to you, or was revoked. |
| `bad_signature` | The signature doesn't match this build. Run `obq publish` again. |
| `version_not_higher` | That version, or a higher one, was already sent. |
| `blob_mismatch` | A file doesn't match its size or hash in the manifest. Build again. |
| `blobs_missing` | Some files haven't arrived. Run the same command again. |
| `already_submitted` | This bundle is already in review. |

## Uploading without obq

If you'd rather use your own tools, these are the requests `obq` makes. Every request carries your
session as `Authorization: Bearer <token>`.

1. `POST /v1/bundles` with `{"manifest": "<openblrq.toml as built>", "signature": <openblrq.sig>}`.
   The answer has a `bundle_id` and a `missing` list of `{path, hash, size}`. Sending the same
   manifest again gives the same bundle and a shorter list.
2. `PUT /v1/bundles/{bundle_id}/blobs/{hash}` with each missing file's bytes as the body.
3. `POST /v1/bundles/{bundle_id}/submit`. Its answer has `status: "queued"` once the bundle is in
   line for review. Submitting again gives the same answer.

Errors are JSON, `{"error": {"code": "...", "message": "..."}}`, with the codes above. Codes never
change meaning once published.
