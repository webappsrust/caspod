# caspod

[![License](https://img.shields.io/github/license/webappsrust/caspod)](LICENSE.md)

## About

Caspod is a self-hosted cloud IDE: a complete development environment in
the browser, running on your own server.

**Status:** in design. There is no code or release yet.

## Features

Planned:

- Isolated container workspaces, with no external container engine
- Editor with code intelligence, formatting and linting built in
- Terminals, Git, tasks, debugging and live preview
- DevContainer and Gitpod configuration support
- Automatic sleep and hibernation of idle workspaces
- Extra machines for running workspaces, shared or your own, through
  `caspod-agent`
- Invite-only accounts by default, with per-user quotas

## Production

Nothing to install yet. Installation instructions come with the first
release.

## Client

A command-line client, `caspod-cli`, is planned alongside the server.

## Configuration

Configuration is generated on first run and edited in the admin panel at
`/server/{admin_path}` (default `administration`). User registration is
`private` by default.

## API

The API is served under `/api/{api_version}`. The planned routes are
listed in [IDEA.md](IDEA.md).

## Other

- [IDEA.md](IDEA.md): what Caspod does
- [SPEC.md](SPEC.md): project overrides and technical contracts
- [AI.md](AI.md): implementation rules

## Development

Development is for contributors. Builds run in the `casjaysdev/rust`
container, so no local Rust install is used.

```bash
git clone https://github.com/webappsrust/caspod
cd caspod
```

## Disclaimer

This software is provided "as is" without warranty of any kind. Use at
your own risk.

- **No Warranty**: The authors are not responsible for any damages, data
  loss, or issues arising from use of this software
- **Not Professional Advice**: This software does not constitute legal,
  financial, medical, or other professional advice
- **Third-Party Services**: If this software connects to external APIs or
  services, their terms of service apply separately
- **Security**: While we strive to follow security best practices, no
  software is guaranteed to be free of vulnerabilities
- **Production Use**: Evaluate thoroughly before deploying in production
  environments

By using this software, you acknowledge that you have read and understood
this disclaimer.

## License

MIT - See [LICENSE.md](LICENSE.md)
