# Reporting a security problem

If you find a vulnerability in OpenBLRQ, in the client, our servers, the SDK, or the sandbox that runs
creator code, please tell us privately first. Don't open a public issue, and don't post it anywhere
until we've had a chance to fix it.

Email: security contact to be published before launch. Until then, open a private security advisory on
[openblrq-sdk](https://github.com/kcuwashere/openblrq-sdk/security/advisories/new).

Please include what you found, how to reproduce it, and what you think the impact is. A minimal proof
of concept helps more than a long write-up.

## What we'll do

We'll confirm we got your report within 3 working days, and keep you updated while we work on it. Once
it's fixed we'll credit you in the release notes if you want to be credited.

## Scope

In scope: the OpenBLRQ client, the platform API, game hosts, the SDK and `obq`, and anything that lets
creator code get outside what the interfaces in openblrq-sdk allow.

Out of scope: denial of service by volume, social engineering of staff or players, physical attacks,
reports from automated scanners without a demonstrated issue, and other people's accounts or data.

## Good faith

We won't take legal action against research done in good faith that stays within this policy: you
only test against your own accounts and experiences, you stop and tell us as soon as you reach anyone
else's data, and you give us reasonable time to fix the problem before disclosing it.
