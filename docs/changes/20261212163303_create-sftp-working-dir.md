---
type: change
title: Create the SFTP working directory and handle a missing working directory
description: SFTPDataStore.Create now creates the requested working directory on the server before changing into it, and no longer attempts to change directories when no working directory is provided.
resource: src/FileBackup/DataStore/SFTPDataStore.py
tags:
  - sftp
  - paramiko
  - working-directory
status: implemented
generated:
  at: 2026-12-12
---

# Create the SFTP working directory and handle a missing working directory

## Summary

`SFTPDataStore.Create` previously called `sftp.chdir(str(working_dir))`
unconditionally after opening the SFTP session. It now constructs the data
store first and, only when a working directory is provided, calls
`MakeDirs(working_dir)` followed by `SetWorkingDir(working_dir)`. The error
raised when the SFTP client cannot be opened now also reports the working
directory.

## Motivation

- When the destination URL contained no working directory, `working_dir` was
  `None` and `str(working_dir)` produced the literal path `"None"`, so the
  `chdir` call failed and the connection could not be used.
- When the destination URL named a working directory that did not yet exist
  on the server, `chdir` failed and the backup aborted instead of creating
  the destination.
- The error template already declared a `Working Dir:` line, but
  `working_dir` was not passed to `format`, so rendering the message itself
  raised a `KeyError` and masked the original error.

## Changes

- `src/FileBackup/DataStore/SFTPDataStore.py`:
  - Replaced the unconditional `sftp.chdir(str(working_dir))` with a guarded
    call to `MakeDirs` and `SetWorkingDir` when `working_dir` is not `None`.
  - `SetWorkingDir` uses `path.as_posix()`, so Windows-style paths are sent
    to the server with forward slashes.
  - Passed `working_dir` to the error message's `format` call.

## Compatibility

- Destinations whose working directory already exists behave as before;
  `MakeDirs` ignores "exists" errors.
- `SFTPDataStore.MakeDirs` issues a single `mkdir`, so only the final path
  component is created. A working directory whose parent directories do not
  exist on the server still fails.
