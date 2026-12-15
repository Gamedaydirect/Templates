# Description

Two new templates for AdminDirector (admindirector.com), a desk for real estate agents and brokerages:

- `admindirector.com.website`: opens the agent's AdminDirector website at www (CNAME to customers.admindirector.com, served through Cloudflare for SaaS custom hostnames) and sends the bare domain to www with a 301 redirect.
- `admindirector.com.agent-email`: MX and SPF for Agent Email, the business email AdminDirector provides through Titan.

Signing key is published at `_dcpubkeyv1.admindirector.com` (3 TXT parts, RS256, x509).

**Linter:** `agent-email` passes `-merge-or-fail` and `-tolerate warn`. `website` passes `-tolerate warn`; `-merge-or-fail` reports only DCTL1038 (info) for the `REDIR301` record. The redirect is intentional: our site lives at www (a CNAME can't sit at the apex on most providers), so visitors who type the bare domain need the redirect to reach it. It is in its own group (`apex`) so it can be applied or left out separately.

## Type of change

- [x] New template
- [ ] Bug fix (non-breaking change which fixes an issue in the template)
- [ ] New feature (non-breaking change which adds functionality to the template)
- [ ] Breaking change (fix or feature that would cause existing template behavior to be not backward compatible)

# How Has This Been Tested?

- [x] Template functionality checked using [Online Editor](https://domainconnect.paulonet.eu/dc/free/templateedit)
- [x] Template file name follows the pattern `<providerId>.<serviceId>.json`
- [x] resource URL provided with `logoUrl` is actually served by a webserver

# Checklist of common problems

- [x] `syncPubKeyDomain` is set
- [x] `warnPhishing` is **not** set alongside `syncPubKeyDomain`
- [x] `syncRedirectDomain` is set whenever the template uses `redirect_uri` in the synchronous flow
- [x] no TXT record contains SPF content (`"v=spf1 ..."`) — `SPFM` is used
- [x] `txtConflictMatchingMode` is set on every TXT record that must be unique (no TXT records in these templates)
- [x] no variable is used as a bare full record value (no variables)
- [x] no bare variable is used as the full `host` label (no variables)
- [x] no variable is used in the `host` field to create a subdomain
- [x] `%host%` does not appear explicitly in any `host` attribute
- [x] `essential` is set to `OnApply` on records the end user may need to modify or remove (none needed: every record is required for the service)

## Online Editor test results

**Editor test link(s):**
- [Test admindirector.com/website example.com/@](https://domainconnect.paulonet.eu/dc/free/templateedit?token=H4sIAFK1IGsC%2F%2B1WbU%2FbMBD%2BK5YlpE00IUkLhUiTqCjTGILxKg2hqnLjozVLYs92EkrV%2F75zX0g7yrSPfKD50Obuubvn7vzInVALmUqZBRpPqNKyFBz0CacxZTwTORcaEiu1n8iMNl4A5yzDANpxkO4Cgm4DuhQJzMIrGBiBaV%2Bsm2JIjSpBGyFzGocNmsqhvNUpokfWKhPv7LwisyOy4brVc1FeIpUC7ZtyiDk5mEQLZWd56Q8FuSFjWWiykQRhllRV5TsElxkTOWE5JwZybkgpECK1IdVIkhRYCUQWMzyxktgREIP9EZfHJ8cYnJJPZz8%2FzzJIdGuCxaTGTEwDyaXFsCIZAfdd70wLNkihu8b3XJKlwziUGefJRTE4hXF3xu6NHTnYFcyN%2FwQuCNH4fkKHWhZqvreqQp8dK7eso%2FPO2TG%2BjqSxLz4lRW7NjURDUhgrM9ycv6mAtbjC5l4QTBurFZiCp7rE1XH35KoZhHWVQ%2Bdkegh25QC4xWw9%2FOb5Fp32pg36LHPo1x30cNnLXuGJ4ZGGBYlFUvw1Y9AXS7ximmXGHftl5P1aaG8Ze0%2BpqyiGudTQN%2FjNbKGRu9UFNGhWpFb0WcVqE0%2F6TKl0jAQNejEFjvivkeZzOcxHypll%2Fz%2FOBu3zxBEXbpy7g4N2tBsFHiQH%2B16LhwfeYL%2FZ8loQttlDGHEO7RXpvqntzeKtxwcGlWAFc7LspBUbGzp1i1301al7Oqw7CqO2H%2BATLvm%2FW%2Fr42dhBHL977isSes1%2FVUDryng3nfQaqMcPhXwo5EMhbykELyOD%2Fzl4nzlYFER7Xhh54e5N0IybrbgV%2BUEzbLXD7SCIg8CtA4yd9zfBu2v11qLbR5ed8no7bYePXy%2B1uOPp6eO36k5dVxfB9%2F1n2VFF83EQ5PDr9gud%2FgFZdRl1IgoAAA%3D%3D)
- [Test admindirector.com/website example.com/homes](https://domainconnect.paulonet.eu/dc/free/templateedit?token=H4sIAGS1IGsC%2F%2B1WbW%2FaMBD%2BK5alSptGQgKF0UiTRkulthNdh9qpL0KRia%2FBWhJntkNKEf995wAFOjrtwz50UuED8t1zL8%2BdH5kZNZDmCTNAgxnNlZwIDuqU04AynoqMCwWRkcqNZEprT4BzlmIA7VpIbwlBtwY1ERFU4SWMtMC0T9ZdMWSNmoDSQmY08Gs0kbG8Ugmix8bkOqjXf2umLtJ42%2BrYKCeSeQ7K1ZMYc3LQkRK5qfLSrzlkmkxlocjOJggzpCxL1yK4TJnICMs40ZBxTSYCIVJpUo4lSYBNgMiiwhMjiRkD0ciP2DwuOcbghLzrX7%2BvMkh0K4LFpMJMTAHJpMGwIhoDdy13pgQbJdDb6vdckpVDW5SeZtFFMfoC017V3Qs7srABLIx%2FBC4bosHdjMZKFvlib2WJPjPN7bKOzrv9YzyOpTZPvlyKzOhLiYao0EamuDl3VwFjcIXNtufNa5sVWA4P6xKD497poOn56yqfrZOpGMzGBbCL2bv%2FybM9Oh%2FOa%2FRRZhCuGQxx2Suu8MDwSsOyiWXSMbap8Vi1EYpVUM4US7W9%2B6vwu6344SrB3TKDrS3iTCoINf4yUyhkYVQBNZoWiREhK9naxKOQ5XkyxVY1ejEPDvvZcLOFMCzDVZecGfb3463RkEeWg7Djbfvc77Q7Tcc7GDWcfb%2FVcQ68%2B5bT8dh9%2B6DdakV%2BY0PKL2p9t5ifjRM0ysMIZrXaTUo21XRut72k2F3Te0bNb3x0Pfz6KyKvmwd%2BXqQSBP8HiQ2l7SayqbXK5W5L6XURG9ZQwG9qelPTm5r%2BhZrwpdP4r4aHzGIbXqPt%2BA3Hb116zaDZCjzP3d%2F3%2FUbng%2Bfhwa4ItFlQneGbuPkaUnVzdPV4dpJeQxz3jr6dHtZL8%2F3m8EzcptcX9XSgLkzz5LDduv3R%2F0TnvwD538UthAoAAA%3D%3D)
- [Test admindirector.com/agent-email example.com/@](https://domainconnect.paulonet.eu/dc/free/templateedit?token=H4sIAJO1IGsC%2F%2B1U207jMBD9FctPoE1Kkl7CRkJatAVptWJB0KJKqKrceJpaSuKs7QSyVffbd9wLJV2KeOSBpzgzZ47nzMULaiArUmaARgtaKFkJDuoHpxFlPBM5FwpiI1Urlhl1ngG%2FWIYB9NxC%2BhsIujWoSsSwDk8gNy5kTKQ7z2tx5NwiycUGWYHSQuY08h2aykQOVYoRc2MKHZ2c%2FJfUiciSptW1UW4siwJUS1cJcnLQsRKFWfHSOzCalAWxFxIOqcAra3J0NTomLOfEzIFoQLo8IapMgRzd3Vwek1kzU2eFm5Za5KA1WekkTV2bYmlEKlkmczIQhuUtq5EpwaYp9Bt5%2FZJk69AWpes8vimnP6HuS6TPD%2FTEwm5hbXwTiD9ScU2jhwU1dWEbcTVC%2B1xqg%2Bdvq%2F4KqYSpsfoe%2FkmRGz2Q6Mye%2FJZZpb%2FtqDHYl3bP85bOO%2BiCfbrgHXRY96smoS5mt9gS1EBFHqclhwhNDarleOnQPzKHyU7vGEdgWxl4YjjwsKnJhhtPCfaomIgtvmCKZdouxTbyoRE63sY%2BUGpvFEkuFUw0fpkpFaZvVAkOzcrUiAl7ZDsTjyesKNIaE9ToRYq9huTrLbGCOTPs7fLvN23CY5u1sDsY9xh4017sdk9D5nZY7LtfAz90pyFn09OuP%2BuFvRdbfXDtD%2B%2F1rn64BegQzG7refrIak2X%2B6PxmrDgPcKCjytsMBq8qqw6w8n0yYExJX9Z%2BqwWxX40fWMHl%2BBzLD%2FH8oONJT67mlXAJ8zCAi%2FouX7g%2Bt2B147a3agTtoJO6IenXzwv8jyrBLRZS1%2FgK%2F3yfabta37B5MgfDeWwgn7xuzO7rwOR3l98n%2Bkk6VfDSzEADub68Ywu%2FwFyWlBGKgkAAA%3D%3D)
- [Test admindirector.com/agent-email example.com/homes](https://domainconnect.paulonet.eu/dc/free/templateedit?token=H4sIAIG1IGsC%2F%2B1UXU%2FbMBT9K5afQEtKkn7RSEirgG1sAvHRDQSqKjd2U2uJHWwnJau6377rtgHSrYhHJvHUxvfc43vuuddzbFiaJcQwHM5xpmTBKVMnFIeY0JQLyhWLjFSNSKbYeQSckRQScN9CjtYQCGumCh6xVXrMhHFZSnjyFPlXHupbJDpeIwumNJcCh76DExnL7yqBjKkxmQ739v4qao%2Bncf3UtVluJLOMqYYuYuCkTEeKZ2bJi6%2BY0SjPkL0QUZZwuLJEO6c3u4gIisyUIc2ATsRI5QlDO1fnn3bRpF6ps8SNc80F0xotdaK6rnWzNCCVzOMpGnBDRMNqJIqTccKOanWdSVQFtEXpUkTn%2BfgbK48k0IstnljYJVsdvgiED6moxuHdHJsys0ac3sD5VGoD%2Fz8u%2FeVScVNC9z34klwYPZAQTB%2F8hlmWXzlqDPjS7HjewnkFXbBJF7yCDvp%2BWifU2eQSLAENmIsoySkL4ahGtRguHPxLCjZ60juEEag6wx4IDDxb92TNPZUpkDo4BqOyEa%2BSMqJIqu1mVOl3tfxhRXC3ZrB381hIxUYafonJFQgxKmcOTvPE8BGZkacjGo1IliUllKohCjwb1ojVvlTlUWLIy2ZsWjiikS2f243c7%2Fqs1fOJ25t0ArfV7bZdQvcjNyC%2BTydtEkU%2BfbbjWx%2BB7Vu%2B0U1YDIhyYhe4n8xIqfFic1q2KQxeozB44woHN4OtEosDmFwfbRlj9Jskj7JB9ZsUOnRgSd4n9n1i%2F5%2BJhRdbk4LREbHYwAs6rh%2B4fnvgNcNmOwx6jaDV6jU7Hzwv9Dwrh2mz0j%2BHt%2F35q44%2Fd4MHftw8L69P1MX910k6u%2B55h19nt33qfTksxI%2FOz%2FupuB2T4OIAL%2F4AuUAAxGoJAAA%3D)
