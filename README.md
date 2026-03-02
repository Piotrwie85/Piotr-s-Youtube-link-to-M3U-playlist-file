# YouTube Link → M3U Converter

A Python script that reads channel definitions from an XML config file and generates a `.m3u` playlist, optionally resolving direct stream URLs via `yt-dlp`.

---

## Requirements

- Python 3.10+
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)

Install the dependency:

```bash
pip install yt-dlp
```

---

## Quick Start

1. Create a `config.xml` file (see format below) in the same folder as the script.
2. Run the script:

```bash
python yt_to_m3u.py
```

A `playlist.m3u` file will be created in the same directory as your config file.

---

## Command-Line Usage

```
python yt_to_m3u.py [OPTIONS]
```

| Option | Shorthand | Description |
|---|---|---|
| `--config PATH` | `-c PATH` | Path to your XML config file (default: `config.xml`) |
| `--dry-run` | `-n` | Print M3U output to the terminal instead of writing a file |
| `--no-resolve` | | Skip yt-dlp stream resolution and embed YouTube URLs as-is |

### Examples

```bash
# Use default config.xml in the current folder
python yt_to_m3u.py

# Use a custom config file
python yt_to_m3u.py --config ~/myplaylists/channels.xml

# Preview output without writing a file
python yt_to_m3u.py --dry-run

# Skip URL resolution (faster, but URLs may not work in all players)
python yt_to_m3u.py --no-resolve

# Combine flags
python yt_to_m3u.py --config my.xml --dry-run --no-resolve
```

---

## XML Config Format

The config file controls which channels are included, where the playlist is saved, and how it's written.

### Minimal Example

```xml
<config>
  <o>
    <filename>playlist.m3u</filename>
    <mode>overwrite</mode>
  </o>

  <channels>
    <channel>
      <n>My Channel</n>
      <url>https://www.youtube.com/watch?v=EXAMPLE</url>
    </channel>
  </channels>
</config>
```

### Full Example

```xml
<config>

  <!-- Output settings -->
  <o>
    <filename>my_playlist.m3u</filename>  <!-- Output filename -->
    <mode>overwrite</mode>                <!-- "overwrite" or "append" -->
  </o>

  <channels>

    <!-- A fully configured channel -->
    <channel>
      <n>NASA Live</n>
      <url>https://www.youtube.com/watch?v=21X5lGlDOfg</url>
      <group>Science</group>
      <logo>https://example.com/nasa-logo.png</logo>
      <enabled>true</enabled>
    </channel>

    <!-- This channel will be skipped -->
    <channel>
      <n>Old Channel</n>
      <url>https://www.youtube.com/watch?v=XXXXXXX</url>
      <enabled>false</enabled>
    </channel>

  </channels>

</config>
```

### Config Reference

#### `<o>` — Output Settings

| Tag | Required | Default | Description |
|---|---|---|---|
| `<filename>` | No | `playlist.m3u` | Name of the output `.m3u` file |
| `<mode>` | No | `overwrite` | `overwrite` replaces the file; `append` adds to it |

#### `<channel>` — Channel Definition

| Tag | Required | Default | Description |
|---|---|---|---|
| `<n>` | No | `Unnamed Channel` | Display name shown in the playlist |
| `<url>` | Yes | — | YouTube video or stream URL |
| `<group>` | No | `General` | Group/category label (used by some M3U players) |
| `<logo>` | No | *(none)* | URL to a channel logo image |
| `<enabled>` | No | `true` | Set to `false` to skip this channel |

---

## How It Works

1. **Parses** your XML config to get the channel list and output settings.
2. **Resolves** each YouTube URL using `yt-dlp` to find the direct, streamable media URL (unless `--no-resolve` is set).
3. **Builds** a standard `.m3u` file with `#EXTINF` metadata lines.
4. **Writes** the file next to your config (overwrite or append, based on the `<mode>` setting).

### Output Format

```m3u
#EXTM3U
#EXTINF:-1 tvg-logo="https://..." group-title="Science",NASA Live
https://...direct-stream-url...
```

---

## Tips & Notes

- **Stream URL expiry:** Resolved stream URLs from `yt-dlp` are time-limited. Regenerate your playlist regularly for live streams.
- **`--no-resolve` mode:** Embeds the raw YouTube page URL. Most media players cannot play these directly, but it's useful for testing your config or inspecting output.
- **Append mode:** When appending, the `#EXTM3U` header from the new content is automatically stripped to avoid duplicates.
- **Channel name fallback:** If a channel's `<n>` tag is missing or set to the default, the title fetched by `yt-dlp` is used instead.
- **Disabled channels:** Any channel with `<enabled>false</enabled>` is silently skipped.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `ERROR: yt-dlp is not installed` | Run `pip install yt-dlp` |
| `ERROR: Config file not found` | Check the path passed to `--config` |
| `[WARN] Could not resolve stream URL` | The YouTube URL may be invalid, private, or geo-restricted. The original URL is used as a fallback. |
| Playlist works in VLC but not another player | Try `--no-resolve` and see if the player can handle YouTube URLs natively, or check player compatibility with the resolved format. |

---

## License

This script is provided as-is. `yt-dlp` usage is subject to its own [license and terms](https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE).
