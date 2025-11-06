# Modal CLI Reference

Quick reference for common Modal CLI commands.

## Setup
Run the setup command to configure the local CLI:
```
modal setup
```

## Core commands
```
modal deploy --stream-logs --tag <version_id|name>
```
Deploy a Modal application, stream logs during deploy, and attach a specific deployment version using `--tag`.

```
modal serve
```
Run web endpoint(s) for a Modal app locally with hot-reload.

```
modal shell
```
Open a command or interactive shell inside a Modal container.

```
modal run <filename>
```
Run a Modal function or a local entrypoint file.

## App management
```
modal app list
```
Show current/recent active apps.

```
modal app logs <id|name>
```
Show logs for the specified app locally.

```
modal app stop <id|name>
```
Stop the specified app.

```
modal app rollback <version_id|name>
```
Rollback the app to a specific version.

## Notes
- Use `<id|name>` to indicate either the app ID or its name.
- Use `<version_id|name>` for deploy/rollback tags.
- Add `--help` to any command for full flag and option details (e.g., `modal deploy --help`).
