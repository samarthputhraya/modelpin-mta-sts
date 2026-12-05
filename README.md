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

`mode: enforce` means that a sender that supports MTA-STS delivers only over TLS, to one of these
hosts, with a valid certificate for it. This applies once the sender has fetched the policy. If no
host passes, the sender must not deliver the message there. RFC 8461 asks it to treat this as a
temporary failure, so it keeps the mail and retries until its retry period ends. RFC 5321
suggests at least four to five days. After that, it returns the mail to its sender as
undeliverable. Senders that also support TLS-RPT (RFC 8460) report failures in a daily summary,
sent to the address in the `_smtp._tls` record.

The policy ran in `mode: testing` from 2026-12-03. The `enforce` policy was published on
2026-12-05, after both hosts were checked directly: TLS 1.3 over IPv4 and IPv6, and a valid
certificate named for each host. Senders that fetch the policy after that get `enforce` at once.
Senders holding the `testing` copy switch when they see the `_mta-sts` id change, or at the latest
when their copy expires, a day after they fetched it. No TLS-RPT report had arrived by then, so
the move rests on those checks, not on reports. The earlier plan was to wait for two weeks of
reports with no failures.

`max_age` stays at one day. A mistake therefore affects senders for at most a day after it is
fixed (the policy edited and the `_mta-sts` id changed), and less for senders that re-check the
id. Mail held back in the meantime arrives at the sender's next retry. If the sender's retry
period has already ended, the mail goes back to its sender. RFC 8461 prefers a `max_age` of weeks,
so one day is a temporary setting. Once TLS-RPT reports have arrived for two weeks and show no
failures, `max_age` becomes one week (`604800`).

Changing the policy takes two steps:
1. Edit `.well-known/mta-sts.txt`.
2. Change the `id` in the `_mta-sts.modelpin.app` TXT record, so senders fetch the new version.

To withdraw it, publish `mode: none` with a short `max_age`, wait until the old `max_age` has
passed, then remove the record (RFC 8461, section 8.3).

`.nojekyll` keeps GitHub Pages from dropping the `.well-known` folder.
