# Contributing to tuigreet

## Before you open a pull request

Search the [open issues][issues] and [pull requests][pulls] first. Send small
fixes directly. For a new option, a change to the login flow, a compatibility
break, or generally anything that can be described as large or breaking, please
open an issue before writing the patch and _thoroughly_ describe the setup that
needs the change, and why.

For a bug report, include `tuigreet --version`, the greetd version, your Linux
distribution, and the exact command greetd uses to start tuigreet. Include only
the relevant configuration, with private values removed. Say whether the problem
occurs in `--mock` or only under greetd. For display issues, include the
terminal size and a screenshot if it helps. Report suspected vulnerabilities as
described in [SECURITY.md](SECURITY.md), not in an issue.

## Working in the repository

Use `nix develop` on NixOS or any Linux system with Nix. Without Nix, install
Rust with rustup and run Cargo from the repository root so it picks up the
nightly pinned in [`rust-toolchain.toml`](rust-toolchain.toml). Run these checks
before sending a Rust patch:

```sh
cargo fmt -- --check
cargo clippy -- -D warnings
cargo clippy --release -- -D warnings
cargo test
```

Formatting is defined in [`.rustfmt.toml`](.rustfmt.toml). Use `cargo fmt` to
format Rust and `nix fmt` for Nix and TOML. Do not mix tree-wide formatting with
a patch that changes behavior. The workspace Clippy settings live in
[`Cargo.toml`](Cargo.toml). If a lint does not apply, prefer a narrow
`#[expect(..., reason = "...")]` and explain the assumption that makes the code
correct. Handle failures from the filesystem, system services, or greetd as
errors rather than panics. For `unsafe` code, document the invariant that makes
the call safe.

### Greeter and login changes

The UI and greetd client live in [`crates/tuigreet`](crates/tuigreet). Use
`cargo run -p tuigreet -- --mock` to check layout, keyboard navigation, or
changes to visible prompts without a running greetd. Check narrow terminals as
well as your normal terminal size if you changed the layout. Run mock mode
without installing it as your login greeter.

The [integration tests](crates/tuigreet/src/integration) exercise greeter
behavior using a greetd stub. Add a test there when a fix depends on a sequence
of prompts or a transition between login states. Use a disposable VM with real
greetd and PAM for changes that depend on the terminal, authentication, or
session startup. Mock mode and the stub do not establish that those paths work
on a real system. For a login-flow change, describe what you tested before and
after authentication, including what happens when a login fails or is canceled.
The existing [NixOS VM check](nix/tests/default.nix) covers greetd startup and
terminal configuration. Run it on x86-64 Linux with the command below; use
`aarch64-linux` on ARM64 Linux.

```sh
nix build .#checks.x86_64-linux.tuigreet-test
```

### User lookup and configuration

System-facing helpers are in [`crates/tuigreet-system`](crates/tuigreet-system).
If you change user enumeration or filtering, run the
[NSS fixture tests](README.md#running-the-tests). They use `libnss_wrapper` and
the accounts in `contrib/fixtures`, rather than the users on your machine. Do
not add real accounts to your system to exercise these tests.

The [configuration crate](crates/tuigreet-config) contains the CLI definitions,
TOML schema, and configuration loading. When changing an option, test how it
behaves when omitted, when set explicitly to its default, and when multiple
configuration sources set it. If the option is reloadable, check that removing
it from a file does not leave the previous value active. Update the
[README](README.md) and [example configuration](contrib/example.config.toml)
where they describe the behavior. For a CLI change, run the generators and
inspect the affected output instead of editing generated files:

```sh
cargo xtask man
cargo xtask comp
```

The defaults are `target/xtask/man` and `target/xtask/completions`. For a
packaging change, run `nix build` and check that the package contains the
expected files. Record user-visible changes in [CHANGELOG.md](CHANGELOG.md),
especially changes to defaults or steps users must take when upgrading.

### Translations

Translations live in [Fluent catalogs](crates/tuigreet-locales/locales). `en-US`
is the fallback. Add new keys there even if other catalogs cannot be updated in
the same patch. When translating, keep message IDs and variable names unchanged.
Check the rendered prompt, not just the syntax of the catalog: a label that fits
in English may be clipped in another language.

## Commits and review

Use scoped subjects, for example `greeter: keep focus on the password prompt` or
`nix: install Fish completions`. Use the crate, feature, or subsystem as the
scope; `docs` and `ci` are enough for documentation and CI changes. If a commit
changes a default or keeps an old path for compatibility, explain why in the
body. Split a series by behavior, not by file: a commit that adds an option
should include the code, tests, and docs needed for that option to make sense on
its own.

In the PR description, state the old and new behavior, link any related issue,
and list the checks you ran. For packaging or login changes, give the test
platform and say what you could not verify. Submit only material you have the
right to contribute under the [project license](LICENSE).

## AI tools

We do not accept pull requests written or submitted by an AI agent, even when a
person clicks Submit. Do not have an agent write the patch, commit messages, PR
description, or review replies for you. The person named on the PR must be able
to explain why the patch belongs here and take responsibility for it after
merge. This matters for a greeter: a patch can pass its tests and still change
what is possible before authentication. Reviewers should not have to establish
which parts of a submission its author understands or has the right to license.

You may use tools to look up an API, read an error, or explore an approach.
Disclose what you used and what it helped with in the PR. Write, review, and
test the actual submission yourself. Maintainers may close a PR that does not
meet these requirements without reviewing the patch.

## Conduct

Disagree about the code without making it personal. Do not harass contributors
or pressure them to review on demand. If the problem should not be discussed in
the thread, contact [NotAShelf][maintainer] privately.

[issues]: https://github.com/tuigreet/tuigreet/issues
[pulls]: https://github.com/tuigreet/tuigreet/pulls
[maintainer]: https://github.com/NotAShelf#-how-to-reach-me
