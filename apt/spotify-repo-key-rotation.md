---
title: Spotify APT repository key rotation
description: Fix NO_PUBKEY errors when Spotify rotates its APT repository signing key
published: true
date: 2026-12-08T09:28:14.000Z
tags: linux, apt, gpg, spotify
editor: markdown
dateCreated: 2026-12-08T09:28:14.000Z
---

## Problem

Spotify rotates the signing key of its APT repository roughly once a year (observed key creation dates: 2021-10-27, 2022-11-14, 2023-11-16, 2024-11-13, 2025-11-21). Hosts that only carry the previous year's key fail `apt update` after the rotation:

```
root@mini:~# apt update
...
Get:3 https://repository.spotify.com stable InRelease [3316 B]
Err:3 https://repository.spotify.com stable InRelease
  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 5384CE82BA52C83A
...
W: GPG error: https://repository.spotify.com stable InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 5384CE82BA52C83A
E: The repository 'https://repository.spotify.com stable InRelease' is not signed.
```

Observed 2026-12-08 on Linux Mint 22.3 (Ubuntu 24.04-based) with the legacy one-line source `deb https://repository.spotify.com stable non-free` and dated key files `spotify-2021-...` through `spotify-2024-...` in `/etc/apt/trusted.gpg.d/`. The repository `InRelease` had been re-signed on 2026-11-09 with the 2025 key, which the host did not have.

## Diagnosis

`NO_PUBKEY` prints the last 16 hex characters of the current signing key ID. Compare it against the installed key files:

```
root@mini:~# for f in /etc/apt/trusted.gpg.d/spotify-*.gpg; do
>   echo "== $f"
>   gpg --show-keys --with-colons "$f" | grep -E '^pub' | cut -d: -f3,5,6
> done
== /etc/apt/trusted.gpg.d/spotify-2024-11-13-C85668DF69375001.gpg
4096:C85668DF69375001:1731510016
...
```

Field 5 is the key ID, field 6 the creation timestamp. The current key is published by Spotify on its [Linux download page](https://www.spotify.com/int/download/linux/) — for this rotation `pubkey_5384CE82BA52C83A.asc`, matching the `NO_PUBKEY` value exactly.

## Fix

Vendor-supported procedure. Verify the key against two independent sources and against the live repository *before* installing it:

```
# 1. Download the key from Spotify's official endpoint
curl -sS -o /tmp/spotify_pubkey.asc \
  https://download.spotify.com/debian/pubkey_5384CE82BA52C83A.asc

# 2. Identity check: fingerprint must end with the NO_PUBKEY ID,
#    UID must be "Spotify Public Repository Signing Key <tux@spotify.com>"
gpg --show-keys --with-colons /tmp/spotify_pubkey.asc | grep -E '^(pub|fpr|uid)'
# pub:-:4096:1:5384CE82BA52C83A:1763710715:1802590715:...
# fpr:::::::::E1096BCBFF6D418796DE78515384CE82BA52C83A:
# uid:...:Spotify Public Repository Signing Key <tux@spotify.com>:...

# 3. Cross-check against an independent keyserver (same fingerprint)
gpg --batch --keyserver hkps://keyserver.ubuntu.com --recv-keys 5384CE82BA52C83A
gpg --export 5384CE82BA52C83A | gpg --show-keys --with-colons - | grep -E '^(fpr|uid)'

# 4. Prove the key actually signs the repository
gpg --dearmor < /tmp/spotify_pubkey.asc > /tmp/spotify_test_key.gpg
curl -sS -o /tmp/InRelease.spotify https://repository.spotify.com/dists/stable/InRelease
gpgv --keyring /tmp/spotify_test_key.gpg /tmp/InRelease.spotify
# gpgv: Signature made Mon Nov  9 10:00:02 2026 CET
# gpgv:                using RSA key E1096BCBFF6D418796DE78515384CE82BA52C83A
# gpgv: Good signature from "Spotify Public Repository Signing Key <tux@spotify.com>"

# 5. Install (additive change; back up first per change procedure)
install -m 0644 -o root -g root /tmp/spotify_test_key.gpg \
  /etc/apt/trusted.gpg.d/spotify-2025-11-21-5384CE82BA52C83A.gpg
```

The installed file name follows the host convention `spotify-<key-creation-date>-<key-id>.gpg`; Spotify's own instructions use the fixed name `/etc/apt/trusted.gpg.d/spotify.gpg` — either works, since apt trusts every `*.gpg` file in `trusted.gpg.d`.

## Verification

Expected result after installing the key (placeholder version — read the actual candidate from your host):

```
root@mini:~# apt update
...
Get:3 https://repository.spotify.com stable InRelease [3316 B]
...
Reading package lists... Done
# no W: GPG error, no E: line

root@mini:~# apt policy spotify-client
spotify-client:
  Installed: (none)
  Candidate: <latest>
  Version table:
     <latest> 500
        500 https://repository.spotify.com stable/non-free amd64 Packages
```

## Rollback

The change is purely additive — no existing file is modified. Rollback is removal of the installed key file:

```
rm /etc/apt/trusted.gpg.d/spotify-2025-11-21-5384CE82BA52C83A.gpg
apt update   # spotify repo fails again, other repos unaffected
```

## Operational notes

* The 2025 key expires **2027-02-14** and the rotation cadence is mid-November; expect the next key around 2027-11. Re-check the official download page then — the key ID changes every year, so hardcoding `pubkey_5384CE82BA52C83A.asc` into automation is only valid until the next rotation.
* The legacy source line without `signed-by=` keeps working through the global `trusted.gpg.d` keyring; no `sources.list` restructuring is required for this fix.
* Do not use `apt-key` (removed on Ubuntu 24.04-based systems) and do not weaken verification (`trusted=yes`, `--allow-unauthenticated`) to silence the error.