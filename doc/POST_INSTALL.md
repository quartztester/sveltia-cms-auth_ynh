After installation, finish the wiring:

1. The GitHub OAuth app at
   <https://github.com/settings/applications/new> must have its
   **Authorization callback URL** set to `https://YOUR_DOMAIN/callback`.
   The Client ID and Client Secret you gave at install time land in the
   app settings and in the `GITHUB_CLIENT_SECRET` line of the env file in
   the app's install directory (`yunohost app setting sveltia_auth
   install_dir`). To change the secret later, edit that line and run
   `systemctl restart sveltia_auth`.
   Double-check the callback URL on the GitHub side really is
   `https://YOUR_DOMAIN/callback`: GitHub always redirects to the registered
   value, so a leftover or demo value (e.g. the upstream
   `*.workers.dev` worker) makes the popup land on someone else's server and
   the CMS sign-in hangs with no error.
2. In your Sveltia/Decap CMS `config.yml`, point the GitHub backend at:

   ```yaml
   backend:
     name: github
     auth_endpoint: https://YOUR_DOMAIN/auth
   ```

3. Make sure your CMS site's hostname is listed in the app's `site_hosts`
   setting (comma-separated) — the authenticator refuses other origins.

Verify the endpoint answers (a portal login will be demanded first):

```bash
curl -I https://YOUR_DOMAIN/auth?provider=github
```
