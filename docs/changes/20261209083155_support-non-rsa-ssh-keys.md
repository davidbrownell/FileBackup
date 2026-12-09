---
type: change
title: Support non-RSA SSH private keys in SFTPDataStore
description: SFTPDataStore now loads private keys of any type supported by paramiko (Ed25519, ECDSA, RSA) instead of RSA only.
resource: src/FileBackup/DataStore/SFTPDataStore.py
tags:
  - sftp
  - ssh
  - paramiko
  - authentication
status: implemented
generated:
  at: 2026-12-09
---

# Support non-RSA SSH private keys in SFTPDataStore

## Summary

`SFTPDataStore.Create` loaded the private key passed as a `Path` with
`paramiko.RSAKey.from_private_key_file`, which only accepts RSA keys. It now
uses `paramiko.PKey.from_path`, which detects the key type from the file and
returns the matching key class (Ed25519, ECDSA, or RSA).

## Motivation

Users authenticating with Ed25519 or ECDSA private keys could not connect to
SFTP destinations, because the RSA-only loader rejected those files. Modern
SSH servers and key-generation defaults favor Ed25519, so restricting
authentication to RSA keys was an unnecessary limitation.

## Changes

- `src/FileBackup/DataStore/SFTPDataStore.py`: replaced
  `paramiko.RSAKey.from_private_key_file(str(path))` with
  `paramiko.PKey.from_path(path)`.
- `uv.lock`: paramiko locked version updated from 5.0.0 to 5.1.0. The
  `pyproject.toml` constraint (`paramiko>=3.5.1`) is unchanged;
  `PKey.from_path` has been available since paramiko 3.2.

## Compatibility

- Existing RSA keys continue to work; `PKey.from_path` returns an `RSAKey`
  for them.
- Password authentication is unaffected.
- Encrypted (passphrase-protected) private keys remain unsupported, as
  before: no passphrase is passed to the loader.
