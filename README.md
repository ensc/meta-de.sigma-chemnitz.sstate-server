# meta-sstate-server

OpenEmbedded/Yocto layer providing client-side integration for the
[sstate-server](https://gitlab-ext.sigma-chemnitz.de/ensc/sstate-server)
shared state and download cache server.

It hooks into bitbake's sstate mirror, premirror, and event handling to
transparently pull from and push to an sstate-server session:

- pulls sstate objects via `SSTATE_MIRRORS`
- pulls sources (`http(s)://`, `ftp://`) and SCM checkouts (`git://`,
  `hg://`) via `PREMIRRORS`
- uploads freshly fetched sources/SCM tarballs and freshly created
  sstate artifacts (including signatures and `.siginfo`) back to the
  server
- keeps the session alive with periodic pings and reports build
  metadata (distro, LSB string) to the server

## Dependencies

- `de.sigma-chemnitz.sstate-server` layer priority is `30`.
- Compatible with the `master`, `wrynose`, `scarthgap`, `kirkstone`,
  and `dunfell` layer series (see `conf/layer.conf`).
- No dependency on other OE layers; only bitbake/`oe.data` core
  facilities are used.

## Layer contents

| Path                                 | Purpose                                                        |
|---------------------------------------|------------------------------------------------------------------|
| `conf/layer.conf`                     | Layer registration and Python library path (`addpylib`)         |
| `classes/sstate-server.bbclass`       | Sets up `SSTATE_MIRRORS`/`PREMIRRORS` and registers the bitbake event handler |
| `lib/sstate_server.py`                | Implementation of the HTTP client (ping, set-info, stats, upload) |
| `mk/sstate-server.mk`                 | Standalone `make` targets to create/manage a server session outside of bitbake |

## Usage

1. Add the layer to `bblayers.conf` and inherit the class globally,
   e.g. in `local.conf` or a distro configuration:

   ```
   INHERIT += "sstate-server"
   ```

2. Obtain a session from the sstate-server and export the required
   variables before invoking bitbake. This can be done manually or via
   the provided `mk/sstate-server.mk` helper:

   ```
   make -f mk/sstate-server.mk sstate-session \
        SSTATE_SERVER_TOKEN=<token> \
        SSTATE_SERVER_API=http://<host>/api
   ```

   This writes `${BUILDDIR}/.sstate-server-session.mk`, which exports
   `SSTATE_SERVER_API`, `SSTATE_SERVER_SESSION`, and
   `SSTATE_SERVER_PATH`. Source it (or `-include` it from your own
   Makefile) before running bitbake.

   Alternatively, store the token permanently in
   `~/.config/openembedded/sstate-server.mk`:

   ```
   SSTATE_SERVER_TOKEN = <token>
   ```

3. Run bitbake as usual. As long as `SSTATE_SERVER_API` and
   `SSTATE_SERVER_SESSION` are set in the environment, mirrors,
   premirrors, and uploads are active automatically.

### Relevant bitbake variables

| Variable                  | Default | Description                                              |
|----------------------------|---------|------------------------------------------------------------|
| `SSTATE_SERVER_API`        | `""`    | Base URL of the sstate-server API; empty disables the layer |
| `SSTATE_SERVER_SESSION`    | `"-"`   | Session id obtained from `/v1/session/new`                |
| `SSTATE_SERVER_PATH`       | `"-"`   | Server-assigned download path for the session             |
| `SSTATE_SERVER_DISABLED`   | `false` | Force-disable the layer even if a session is configured   |

### `mk/sstate-server.mk` targets

| Target                          | Purpose                                        |
|-----------------------------------|--------------------------------------------------|
| `sstate-session`                  | Create a new session (requires `SSTATE_SERVER_TOKEN`) |
| `sstate-check`                    | Ping the current session                        |
| `sstate-disable-push` / `-pull`   | Disable upload/download for the session          |
| `sstate-filter-*`                 | Restrict sharing to same-project/branch/distro/lsb, owner, or non-guest sessions |
| `sstate-close`                    | Close the session                               |

## Known limitations

Several TODOs remain in `classes/sstate-server.bbclass` and
`lib/sstate_server.py`, notably:

- `SRCREV` is not correctly expanded for the `git://` premirror
  pattern yet.
- Automatic session-disable on `403` responses does not work across
  recipe contexts (module state is not shared between bitbake
  workers).
- `.siginfo` upload happens via a manual `bb.siggen.dump_this_task()`
  call since `SSTATEPOSTCREATEFUNCS` runs before the `.siginfo` file
  exists.

## License

SPDX-License-Identifier: `GPL-2.0-only OR GPL-3.0-only`

See [`COPYING.GPLv2`](COPYING.GPLv2) and [`COPYING.GPLv3`](COPYING.GPLv3)
for the full license texts.
