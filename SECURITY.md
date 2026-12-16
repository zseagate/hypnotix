# Security Policy

## Supported Versions

Only the latest release on `main` receives security fixes.

| Version | Supported |
| ------- | ---------- |
| main    | ✅ |
| older   | ❌ |

## Reporting a Vulnerability

If you find a security issue (e.g., a stream URL that is a private/paid endpoint, an XSS in a script, or an accidentally committed credential), please report it privately:

- Do **not** open a public issue
- Email the maintainer: zseagate@qq.com
- Include the affected file/script and reproduction steps

We aim to acknowledge reports within 72 hours and will credit reporters (if they wish) in the release notes.

## What Is Not a Security Issue

- IPTV streams that require a paid subscription (user's own provider credentials)
- Changes to the public broadcast endpoints listed in `channels.json`
- YouTube rate limits or temporary blocks by YouTube (they are handled in `scripts/update_playlist.py`)

## Credential Handling

- Do not commit real credentials, tokens, or private provider keys
- Existing `.gitignore` excludes `.env`, `*.keyring`, and secrets files
- The README states: nothing in this repo contains credentials, tokens or secrets