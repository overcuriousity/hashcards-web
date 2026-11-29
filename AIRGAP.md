# Airgapped install

hashcards-web is one binary and needs no network at run time (OIDC sign-in needs a reachable identity provider if you configure one).

## What to carry across

From the release page: the archive for your platform and its checksum. Check it on the connected machine.

## Install

Unpack the archive, put the `hashcards` binary on the `PATH`, copy `config.example.toml` to `hashcards.toml` and edit it, then start it as described in `README.md`. `install.sh` downloads from GitHub and has no offline mode yet.

## Update and rollback

Replace the binary; keep the previous one to roll back. Back up the data directory before an update.

## TLS

The server speaks plain HTTP. Put a reverse proxy in front with a certificate from a local CA or a self-signed one.

## Offline build

Vendor the dependencies on a connected machine (`cargo vendor`), copy the tree, and build with `cargo build --release --offline --locked`.
