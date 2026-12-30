# video-transcripts-skill

An agent skill that turns a public video or podcast link into a timestamped transcript. It works with
TikTok, YouTube, Instagram Reels, X, Facebook, Apple Podcasts, Spotify and Deezer links and RSS feeds.

The skill is one Markdown file, [`skills/aemon-video-transcripts/SKILL.md`](skills/aemon-video-transcripts/SKILL.md).
It tells the agent which Apify Actor fits each link, how to estimate the cost and cap it, and how to check
that the transcript really belongs to the link before quoting it. There are no scripts in this repository.

We build and maintain these Apify Actors; using them costs money on your own Apify account, from $0.002
per YouTube video and $0.005 per TikTok (free-plan prices on 30 Dec 2026, see the skill for the full table).

## What the agent does with it

1. Sorts your links by platform and picks the Actor:
   - TikTok videos and profiles: [TikTok Transcript Scraper](https://apify.com/aemon/tiktok-transcript-scraper)
   - YouTube videos, Shorts, playlists, channels and searches with captions: [YouTube Transcript Scraper](https://apify.com/aemon/youtube-transcript-scraper)
   - Instagram, X, Facebook, YouTube videos without captions, and media files: [Video to Text](https://apify.com/aemon/video-to-text-for-ai)
   - Podcasts: [Podcast to Text](https://apify.com/aemon/podcast-audio-to-text)
2. Tells you the estimated cost and waits for your yes above $1.
3. Runs the Actor on your Apify account, through the Apify MCP server or the Apify API with a dollar cap.
4. Checks every row: the right link, real speech, a plausible amount of speech for the length, and quotes
   that appear in the transcript with their second.
5. Answers, and lists every link that did not deliver and why. Failed links are not charged.

## Install

Claude Code reads skills from a folder per skill:

- for all your projects: copy `skills/aemon-video-transcripts` to `~/.claude/skills/aemon-video-transcripts`
- for one project: copy it to `.claude/skills/aemon-video-transcripts` in that project

Or install it with the open skills CLI: `npx skills add aemon-cz/video-transcripts-skill`

Other agents that read `SKILL.md` folders can use the same folder. Then connect the Apify MCP server, signing
in with OAuth when your client opens the browser:

```json
{
  "mcpServers": {
    "aemon-transcripts": {
      "url": "https://mcp.apify.com?tools=aemon/video-to-text-for-ai,aemon/tiktok-transcript-scraper,aemon/youtube-transcript-scraper,aemon/podcast-audio-to-text"
    }
  }
}
```

Or skip MCP and set `APIFY_TOKEN` in your environment; the skill shows the API call (curl 8.3 or newer).

## Try it

Ask your agent: "Transcribe https://www.tiktok.com/@apifylife/video/7338085038258457889 and tell me the
first sentence with its timestamp." One TikTok under 2 minutes costs $0.005 plus Apify's $0.00005 start.

## Limits

Public content only, nothing behind a login. YouTube captions are read as they are; a video without them
goes to Video to Text at the higher YouTube price. Spotify exclusives without a public feed cannot be
transcribed. Automatic captions and speech recognition can misspell names.

## License

MIT, see [LICENSE](LICENSE). Questions or a link that does not work: open an issue here.
