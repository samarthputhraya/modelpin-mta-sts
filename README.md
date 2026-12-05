# MTA-STS policy for modelpin.app

This repository serves one file, through GitHub Pages:

https://mta-sts.modelpin.app/.well-known/mta-sts.txt

It is the MTA-STS policy (RFC 8461) for mail sent to `@modelpin.app`. Mail servers that support
MTA-STS read it and deliver only over TLS to the mail hosts it names:

```
version: STSv1
mode: enforce
mx: mx1.improvmx.com
mx: mx2.improvmx.com
max_age: 86400
```

`mode: enforce` means a sender that supports MTA-STS delivers only over TLS, to one of these
hosts, with a valid certificate for it. If it cannot, it keeps the mail and retries rather than
deliver it in clear. A failure is also reported to the TLS-RPT address in the `_smtp._tls`
record.

The policy ran in `mode: testing` from 2026-12-03 and moved to `enforce` on 2026-12-05, after
both hosts were checked directly: TLS 1.3 over IPv4 and IPv6, and a valid certificate named for
each host. `max_age` stays at one day, so a mistake lasts at most a day. After two weeks of
TLS-RPT reports with no failures, it becomes one week (`604800`).

Changing the policy takes two steps:
1. Edit `.well-known/mta-sts.txt`.
2. Change the `id` in the `_mta-sts.modelpin.app` TXT record, so senders fetch the new version.

To withdraw it, publish `mode: none` with a short `max_age`, wait until the old `max_age` has
passed, then remove the record (RFC 8461, section 8.3).

`.nojekyll` keeps GitHub Pages from dropping the `.well-known` folder.
