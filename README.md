# code-ahead.com — MTA-STS policy host

Serves `https://mta-sts.code-ahead.com/.well-known/mta-sts.txt` via GitHub Pages
(HTTPS auto via Let's Encrypt; CAA on code-ahead.com allows letsencrypt.org).

Moved off the Hetzner/Stalwart box on 2026-05-17: production mail is Hostinger
(`mx1/mx2.hostinger.com`), so the MTA-STS policy must not depend on a server
that no longer receives mail. `.nojekyll` is required so Pages serves the
dotfolder `.well-known/`.

Policy stays `mode: testing` until new-mail delivery is confirmed stable, then
flip to `enforce` and raise `max_age`. Do NOT touch code-ahead.com SPF/DKIM:
the Perfex CRM sends client proposals via Resend→SES (needs include:amazonses.com
+ resend._domainkey).
