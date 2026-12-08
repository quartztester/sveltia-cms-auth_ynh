### Requirements to use it

1. A GitHub **OAuth app of your own** whose *Authorization callback URL* is
   `https://your-auth-domain/callback`. GitHub redirects back to this exact
   registered URL after the sign-in, no matter which client started the flow
   — a callback left pointing at the upstream hosted demo
   (`sveltia-cms-auth.fzqaehpp.workers.dev`) will silently hand the
   authorization code to that demo box instead of your server.
2. Its client ID and secret, provided at install time; the client ID can be
   changed later in the app's settings panel, the secret only by editing the
   env file (see below). Never reuse the demo worker's public client ID:
   its secret is not yours and the flow cannot complete.
3. In your CMS `config.yml`: `base_url: https://your-auth-domain` (or
   `auth_endpoint: https://your-auth-domain/auth`).

### Limitations / caveats

- Must be installed at the **root of a domain** (`/`): GitHub registers a single fixed callback URL per OAuth app.
- GitHub only; GitLab env support exists upstream but is not exposed by this package.
- The app is stateless by design — no database, no data dir; upgrades only swap the pinned worker source.
- Headless endpoint: it answers a browser popup opened by the CMS and otherwise emits redirect/error pages only, so there is no UI to screenshot.

The service runs as a systemd unit (`systemctl status sveltia_auth`), listens
on a loopback port (`yunohost app settings sveltia_auth port`) and logs to
`/var/log/sveltia_auth/sveltia_auth.log`.

Verify the OAuth endpoints without a browser (bypasses SSO by hitting the loopback port directly):

```bash
port=$(yunohost app settings sveltia_auth get port)
curl -s -o /dev/null -D - "http://127.0.0.1:$port/auth?provider=github&site_id=YOUR_CMS_HOST"
# expect: 302 + Location: https://github.com/login/oauth/authorize?... + csrf-token cookie

curl -s "http://127.0.0.1:$port/auth?provider=github&site_id=evil.example"
# expect: an error page mentioning the domain is not allowed
```

Public requests first pass through YunoHost SSO (main permission defaults to
admins); adjust access with `yunohost user permission update sveltia_auth.main`.

Rotating the GitHub client secret: the secret lives only in the env file in
the app's install directory (the config panel deliberately has no secret
field — YunoHost 12 wipes password-type values from settings). Edit it there
and restart:

```bash
install_dir=$(yunohost app setting sveltia_auth install_dir)
sudo editor "$install_dir/env"    # update GITHUB_CLIENT_SECRET
systemctl restart sveltia_auth
```
