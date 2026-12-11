# youtube-transcript-toolkit

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-CleanTranscript-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/lbjobeohjnfkkhjdolkhngikbecnabeo)
[![Microsoft Edge Add-ons](https://img.shields.io/badge/Edge%20Add--ons-CleanTranscript-0078D7?logo=microsoftedge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/nlihobpplapgcddcnalcanlliclgkdfh)
[![Firefox Add-ons](https://img.shields.io/badge/Firefox%20Add--ons-CleanTranscript-FF7139?logo=firefox&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/cleantranscript/)
[![PyPI](https://img.shields.io/badge/PyPI-cleantranscript-3775A9?logo=pypi&logoColor=white)](https://pypi.org/project/cleantranscript/)
[![npm](https://img.shields.io/badge/npm-cleantranscript--cli-CB3837?logo=npm&logoColor=white)](https://www.npmjs.com/package/cleantranscript-cli)
[![Remote MCP](https://img.shields.io/badge/MCP-cleantranscript.com%2Fmcp-1b2823)](https://cleantranscript.com/mcp)

Zero-dependency Node.js library, CLI, CSV datasets, Markdown checklists, official Chrome & Edge extensions, and **free hosted Remote MCP Server** for extracting, cleaning, and converting YouTube transcripts across `.json3`, `.srt`, `.vtt`, `.txt`, and Obsidian-ready `.md`.

## Free Hosted Remote MCP Server (Claude Desktop, Cursor & ChatGPT)

Need YouTube transcripts directly inside **Claude Desktop**, **Cursor**, **Windsurf**, or any MCP client without running a local Python/Node server or signing up for an API key?

- **Hosted Streamable HTTP Endpoint**: `https://cleantranscript.com/mcp`
- **Authentication**: None required (no login, no API key)
- **Free Tier**: 10 unique public YouTube videos/day per network (7-day edge cache; cached videos don't count)
- **Tools Exposed**: `get_youtube_transcript`, `find_in_transcript`, `get_video_transcript_metadata`
- **Official Docs**: [https://cleantranscript.com/mcp](https://cleantranscript.com/mcp)

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "cleantranscript": {
      "url": "https://cleantranscript.com/mcp"
    }
  }
}
```

### Claude Desktop

Open **Settings → Connectors → Add custom connector** and enter:

```text
https://cleantranscript.com/mcp
```

Save without authentication — works with standard `watch?v=`, `youtu.be/`, `/shorts/`, `/live/`, and `/embed/` URLs.

## What Is Included

- **Node.js ESM Library (`src/index.mjs`)** — Parse YouTube `json3` caption payloads and `.srt`/`.vtt` files (including deduplicating rolling `yt-dlp` auto-captions and stripping inline `<c>` tags), extract YouTube video IDs across all URL formats (`watch`, `youtu.be`, `shorts`, `live`, `embed`), strip timestamps, and export valid SRT, WebVTT, TXT, or Markdown with Obsidian YAML frontmatter.
- **CLI (`bin/yt-caption-clean.mjs`)** — Clean raw pasted transcripts or convert subtitle files from stdin or disk with zero external dependencies.
- **Reference CSV Data (`data/`)**
  - [`data/subtitle-format-comparison.csv`](data/subtitle-format-comparison.csv) — Side-by-side specification table for SRT, WebVTT, Plain Text, and Markdown.
  - [`data/timestamp-overhead-benchmark.csv`](data/timestamp-overhead-benchmark.csv) — Measured character, line-break, and estimated token reduction (4 chars/token) when stripping timestamps across 5-, 30-, and 90-minute transcripts (~3.2s average cue length).
  - [`data/timestamp-cleanup-regex.csv`](data/timestamp-cleanup-regex.csv) — Tested Regex patterns for YouTube panel text, bracketed timecodes, SRT, WebVTT, and rolling `<c>` tags.
- **Markdown Checklists (`docs/`)**
  - [`docs/regex-cleanup-cheatsheet.md`](docs/regex-cleanup-cheatsheet.md) — Two-pass Find & Replace recipes for VS Code and Google Docs.
  - [`docs/obsidian-frontmatter-template.md`](docs/obsidian-frontmatter-template.md) — Obsidian YAML frontmatter schema for archived video transcripts.
  - [`docs/subtitle-format-spec-checklist.md`](docs/subtitle-format-spec-checklist.md) — Validation checklist for SRT and WebVTT files.

## Quick Start

Requires Node.js 18 or later (zero dependencies).

```bash
# Run the test suite
npm test

# Strip timestamps and join broken lines from a pasted YouTube transcript
cat raw-transcript.txt | node bin/yt-caption-clean.mjs --no-timestamps --join

# Convert a rolling yt-dlp .vtt file into Obsidian Markdown with YAML frontmatter
node bin/yt-caption-clean.mjs captions.en.vtt -f md --obsidian-yaml --title "Talk Title" --url "https://www.youtube.com/watch?v=jNQXAC9IVRw"

# Convert YouTube json3 captions to valid SubRip (.srt)
node bin/yt-caption-clean.mjs captions.json3 -f srt > captions.srt
```

## Library Usage

```js
import { parseTimedSubtitles, formatSRT, formatMarkdown, stripTimestamps } from './src/index.mjs';

const segments = parseTimedSubtitles(vttContent);
const srt = formatSRT({ segments });
const md = formatMarkdown(
  { title: 'Sample Talk', videoId: 'jNQXAC9IVRw', segments },
  { includeTimestamps: true, includeFrontmatter: true },
);
const cleanText = stripTimestamps(rawPanelCopy, { joinLines: true });
```

## Browser Version & Multilingual Web Tools

For a browser-based version that reads public YouTube captions directly and exports SRT, VTT, TXT, or Obsidian Markdown without local setup, see [CleanTranscript](https://cleantranscript.com/) or jump straight to a specialized tool:

| Workflow / Language | Direct Web Tool |
| :--- | :--- |
| Plain text (no timestamps) | [YouTube to TXT without timestamps](https://cleantranscript.com/youtube-to-txt) — remove timestamps from YouTube transcript in 1 click |
| AI Agents / Claude / Cursor | [CleanTranscript Remote MCP Server](https://cleantranscript.com/mcp) (stateless Streamable HTTP) |
| 日本語 (ChatGPT 向け文字起こし) | [YouTube 文字起こし ChatGPT](https://cleantranscript.com/ja/youtube-transcript-for-chatgpt) |
| 日本語 (SRT / VTT 字幕保存) | [YouTube 字幕 ダウンロード](https://cleantranscript.com/ja/youtube-subtitle-downloader) |
| Español | [extraer texto de video de YouTube](https://cleantranscript.com/es/) |
| Português | [extrair legendas YouTube](https://cleantranscript.com/pt/) |
| 繁體中文 | [YouTube 影片逐字稿生成](https://cleantranscript.com/zh-tw/) |

### Related Guides, Extensions & Ecosystem Listings
- [Chrome Web Store — CleanTranscript 1-Click Extension (Zero Host Permissions)](https://chromewebstore.google.com/detail/lbjobeohjnfkkhjdolkhngikbecnabeo)
- [Microsoft Edge Add-ons — CleanTranscript 1-Click Extension](https://microsoftedge.microsoft.com/addons/detail/nlihobpplapgcddcnalcanlliclgkdfh)
- [Firefox Add-ons (AMO) — CleanTranscript 1-Click Extension](https://addons.mozilla.org/en-US/firefox/addon/cleantranscript/)
- [PyPI — `cleantranscript` Zero-Dependency Python CLI](https://pypi.org/project/cleantranscript/)
- [Shipping a Zero-Host-Permission MV3 YouTube Transcript Extension + Official MCP (DEV.to)](https://dev.to/linnan_zhao_341fdab384c18/shipping-a-zero-host-permission-youtube-transcript-extension-to-chrome-edge-mv3-official-mcp-25h6)
- [SRT vs WebVTT for YouTube Subtitles & Stateless MCP on Cloudflare (DEV.to)](https://dev.to/linnan_zhao_341fdab384c18/srt-vs-webvtt-for-youtube-subtitles-byte-level-diff-hosting-a-stateless-mcp-server-on-cloudflare-3k98)
- [How Removing Timestamps Saves 14% LLM Tokens on YouTube Transcripts (Hashnode)](https://cleantranscript.hashnode.dev/how-removing-timestamps-saves-14-llm-tokens-on-youtube-transcripts-srt-vs-vtt-spec)
- [YouTube 文字起こし・字幕抽出ワークフロー (Qiita)](https://qiita.com/zhaoln2027/items/373cd664f1788799f43f) · [Zenn (@cleantranscript)](https://zenn.dev/cleantranscript)
- [Cómo extraer texto de un video de YouTube gratis ES & PT (Blogger)](https://cleantranscript.blogspot.com/2026/12/como-extraer-texto-de-un-video-de.html)
- [YouTube 影片逐字稿生成與去時間軸指南 (Telegraph)](https://telegra.ph/YouTube-%E5%BD%B1%E7%89%87%E9%80%90%E5%AD%97%E7%A8%BF%E7%94%9F%E6%88%90%E8%88%87%E5%8E%BB%E6%99%82%E9%96%93%E8%BB%B8%E5%AE%8C%E6%95%B4%E6%8C%87%E5%8D%97ChatGPTObsidian-%E8%88%87%E7%80%8F%E8%A6%BD%E5%99%A8%E6%93%B4%E5%85%85%E5%8A%9F%E8%83%BD-12-11)
- [CleanTranscript MCP on mcpservers.org](https://mcpservers.org/servers/cleantranscript-com-mcp) · [Serverdex](https://serverdex.io/server/com-cleantranscript-youtube-transcript) · [mcptry](https://mcptry.com/servers/com.cleantranscript/youtube-transcript)

## License

MIT
