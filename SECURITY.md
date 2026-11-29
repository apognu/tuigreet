# Security policy

## Where to report

Send suspected vulnerabilities through [GitHub's private reporting form][report]
or directly to NotAShelf. Do not open a public issue or PR to ask whether
something is a vulnerability. A patch posted in public can disclose the bug
before users have an update. If a public issue already exists, move the security
details to a private channel rather than adding them to the thread.

- **Matrix:** Start an end-to-end encrypted direct chat with
  [`@raf:notashelf.dev`][matrix]. Verify the recipient before sending the
  report.
- **OpenPGP email:** Write to `raf@notashelf.dev`. Encrypt the message and any
  attachments with the [published key][pgp] and keep the subject free of
  sensitive details. The primary fingerprint is
  `95C4 429F 3C52 69A5 844B  7499 2445 AC35 9CDF 26C9`. If the key has expired
  or the fingerprint does not match, use another channel to confirm the current
  key rather than sending the report in cleartext.
- **Signal:** Ask for the current Signal contact link over Matrix or encrypted
  email. Verify the safety number before sending the report.

## What to send

An initial report does not need a patch or a complete explanation. Tell us what
happened, what you expected, and why it matters. For a login issue, say what
kind of access was needed, whether anyone had authenticated yet, and whose
session or data was affected. Distinguish what you observed from what you
suspect could also happen.

Include the tuigreet and greetd versions. If the package came from a Linux
distribution, include the package revision; distributions can backport fixes
without changing the upstream version. If you built from source, include the
commit. Include the relevant parts of the greetd and tuigreet configuration, any
required non-default options, and whether the behavior survives a restart. If
you already have a short reproduction or a log excerpt, send it privately. Use a
system you control and remove passwords, tokens, and personal data from anything
you send. Do not test on other people's login consoles.

## After you report

We will use the private thread to confirm the affected configurations, discuss
mitigations, and coordinate disclosure. Please wait to publish details or a
patch until we have agreed on a disclosure date. If you already have a deadline,
mention it in your report. Tell us whether you want credit and what name or
handle to use. For published fixes, the [advisory page][advisories] records the
affected versions, the fix, and any workarounds.

## Updates and the session command advisory

Use a current [upstream release][releases] or a package from your distribution
with the relevant fix backported. For [GHSA-mxvf-pppw-gqp3][session-advisory],
the first fixed upstream release is **0.11.2**. Earlier versions are treated as
affected; versions before 0.11.0 are end of life. If your distribution's build
has an older version number, check its package changelog or advisory for a
backport. Do not infer that a package is fixed just because it is the latest one
in your repository.

The fix removes editing of free-form session commands at the greeter and ignores
legacy free-form commands in the session cache. Administrators can still
configure a command and users can still select installed desktop sessions.
Disabling `--remember-session` alone is not a fix. If you cannot upgrade
immediately, restrict access to the login console or switch to a different
greeter until a patched package is available.

[report]: https://github.com/tuigreet/tuigreet/security/advisories/new
[matrix]: https://matrix.to/#/@raf:notashelf.dev
[pgp]: https://github.com/notashelf.gpg
[releases]: https://github.com/tuigreet/tuigreet/releases
[advisories]: https://github.com/tuigreet/tuigreet/security/advisories
[session-advisory]: https://github.com/tuigreet/tuigreet/security/advisories/GHSA-mxvf-pppw-gqp3
