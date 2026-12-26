# Upload source ZIP here once

Upload the exact file:
`live-studio-windows-gaming-pro-v0.10.9.zip`

The committed path must be:
`source_bundle/live-studio-windows-gaming-pro-v0.10.9.zip`

Use the prepared ZIP from ChatGPT. Do not upload:
- `.env` files
- API keys, GitHub tokens, passwords
- user data, recordings, chat logs
- `node_modules`

After upload:
1. Open the repository's Actions tab.
2. Select "Build and publish LIVE Studio for Windows".
3. Select "Run workflow" on branch `main`.

The workflow verifies the SHA-256 and package version before building.