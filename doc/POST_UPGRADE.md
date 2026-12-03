If you bumped the pinned upstream commit, re-verify the OAuth flow from the
CMS popup afterwards; a GitHub app client ID/secret rotation is applied
without an upgrade (client ID via the settings panel, secret by editing the
env file in the install directory and restarting the service).
