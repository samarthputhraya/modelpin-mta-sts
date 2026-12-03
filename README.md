# MTA-STS policy for modelpin.app

This repository serves one file, through GitHub Pages:

https://mta-sts.modelpin.app/.well-known/mta-sts.txt

It is the MTA-STS policy (RFC 8461) for mail sent to `@modelpin.app`. Mail servers that support
MTA-STS read it and deliver only over TLS to the mail hosts it names:

```
version: STSv1
mode: testing
mx: mx1.improvmx.com
mx: mx2.improvmx.com
max_age: 86400
```

`mode: testing` means a failure is reported (to the TLS-RPT address in the `_smtp._tls` record)
but mail is still delivered. After two weeks of reports with no failures, the mode becomes
`enforce`.

Changing the policy takes two steps:
1. Edit `.well-known/mta-sts.txt`.
2. Change the `id` in the `_mta-sts.modelpin.app` TXT record, so senders fetch the new version.

To withdraw it, publish `mode: none` with a short `max_age`, wait until the old `max_age` has
passed, then remove the record (RFC 8461, section 8.3).

`.nojekyll` keeps GitHub Pages from dropping the `.well-known` folder.
