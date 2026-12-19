# Persistent systemd install

Keep the Python environment, application files and native Copilot executable outside disposable build directories. The default `make run` environment is for development; a cleanup can remove it.

The [example unit](../deploy/ms-durable.service) uses this layout:

| Path | Purpose |
| --- | --- |
| `/opt/ms-durable/app` | Application source and bundled static assets |
| `/opt/ms-durable/venv` | Python environment installed at its final path |
| `/opt/ms-durable/copilot` | Pinned native Copilot runtime |
| `/etc/ms-durable/service.env` | Operator-owned configuration and credential references |
| `/var/lib/ms-durable` | Persistent database, native state and coding workspace |
| `/run/ms-durable` | Temporary runtime files, recreated by systemd |

Use a dedicated non-root `ms-durable` account, or edit the unit for your existing service account. Native tools have that account's authority. Provision credentials through a protected file or secret manager; do not put tokens in unit arguments or version control.

From the source checkout, install the locked dependencies directly into the final environment. Do not move an existing virtual environment: its scripts can contain absolute paths.

```sh
make install VENV=/opt/ms-durable/venv
COPILOT_CLI_EXTRACT_DIR=/opt/ms-durable/copilot \
  /opt/ms-durable/venv/bin/python -m copilot download-runtime
make VENV=/opt/ms-durable/venv check
make VENV=/opt/ms-durable/venv \
  COPILOT_CLI_EXTRACT_DIR=/opt/ms-durable/copilot test-native
```

Run installation as an account that can write `/opt/ms-durable`. Make still puts build and test caches under its project-scoped disposable root; the explicit `VENV` keeps the installed environment persistent. Copy `agent/`, `static/` and `LICENSE` into `app/`, excluding `__pycache__`. Source files, virtual environments and runtime executables must be readable by the service account. Provision writable data and workspace directories separately.

Configure `/etc/ms-durable/service.env` with the bind address, `MS_DURABLE_DATA`, `MS_DURABLE_CWD`, authentication and optional TLS paths described in the [reference](reference.md#configuration). Preserve existing paths when migrating a service. TLS private keys and the web token must remain private. Browser token authentication stays enabled unless explicitly disabled by the operator.

Install the example as `/etc/systemd/system/ms-durable.service`, then run `systemctl daemon-reload` and `systemctl enable --now ms-durable.service`. When replacing a transient unit, stop it first and ensure the new unit's `FragmentPath` resolves to `/etc/systemd/system/` before starting it.

Before an upgrade, wait for queued and running turns to settle. Stop the old service gracefully, install the verified application and runtime, and start one service process against the existing state directory. Check authenticated `/api/health`, the session catalogue and model discovery before returning to work. A successful restart must not replay interrupted turns.

The native runtime download is separate from application startup. `COPILOT_CLI_EXTRACT_DIR` in the unit points at the installed runtime, so the service does not depend on the developer's download cache or test environment.
