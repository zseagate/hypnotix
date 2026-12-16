# Contributing to hypnotix

Thank you for considering contributing to this project! This repo contains tooling and curated playlists for [Hypnotix](https://hypnotix.org) IPTV player on Linux.

## How to Contribute

### 1. Reporting Issues
- Check existing [Issues](https://github.com/zseagate/hypnotix/issues) first
- Use the issue templates when available
- For playback problems, include:
  - `libmpv` version (`mpv --version`)
  - Hypnotix version
  - Stream URL (if public)
  - `scripts/verify_news.py` output or relevant script logs

### 2. Adding/Updating Stream Sources
The curated news playlist is defined in `channels.json`:
```json
{
  "name": "Channel Name",
  "group": "Category (e.g. 新聞-中文)",
  "kind": "youtube",
  "channel_id": "UCxxxxxxxxxxxxxxxxxxxxx",
  "last_live_id": "optional_cached_video_id"
}
```
- YouTube channels: add to `channels` array with `kind: "youtube"` and the YouTube channel ID (UC...)
- HLS streams: add with `kind: "hls"` and the `url` field
- Optional channels that may be blocked locally: add to `optional` array

After editing `channels.json`, run locally to test:
```bash
python3 scripts/update_playlist.py
python3 scripts/verify_news.py
```

### 3. Improving Scripts
- Keep scripts compatible with Python 3.10+ and standard library where possible
- Follow existing code style (4-space indent, type hints encouraged)
- Add docstrings for new functions
- Test with `scripts/verify_news.py` and `scripts/classify.py` before submitting

### 4. Pull Request Process
1. Fork the repo and create a branch: `git checkout -b my-improvement`
2. Make your changes with clear commit messages
3. Run the verification scripts locally
4. Submit a PR with a description of what changed and why
5. CI will run `update_playlist.py` and verify the playlist regenerates correctly

### 5. Playlist Curation Guidelines
- **No private/paid streams** — only publicly accessible broadcast endpoints
- **Verified playback** — each entry should work in Hypnotix/libmpv
- **Categorization** — use existing Chinese group names (央视/卫视/新聞-中文/新聞-英文/海外/体育/影视/少儿/音乐/纪录/综艺)
- **YouTube live** — prefer `watch?v=` URLs (the `/live` form doesn't play in mpv)

## Development Setup
```bash
sudo apt install hypnotix yt-dlp ffmpeg curl python3-gi python3-requests
python3 scripts/verify_news.py   # sanity check
```

## Questions?
Open a [Discussion](https://github.com/zseagate/hypnotix/discussions) or issue.