# Taisly: Schedule Social Posts

Schedule delayed posts of short vertical videos from Claude to TikTok, Instagram Reels, YouTube Shorts, X and Facebook through Taisly.

This plugin connects Claude to the Taisly remote MCP server and adds a skill for a safe scheduling workflow: check your connected accounts, validate the video and caption, confirm the exact accounts and publish time with you, create the scheduled post, then check whether each destination was published.

## What you can do

- Schedule a post for a specific date, time and time zone.
- Post to several accounts at once.
- Upload a video from your computer, or use a public video URL.
- Validate the video and caption against each platform's rules before scheduling.
- Check delivery status per platform and review recent post history.

## Setup

1. Add the plugin in Claude.
2. Sign in to Taisly when asked. Authorization uses OAuth, so no API key is needed.
3. Ask Claude, for example: "Schedule this video for tomorrow at 10:00 on my TikTok and YouTube Shorts accounts."

## Three ways to add a video

- **File in the chat:** drag a video into the chat or point to a file on your computer. If the agent can't send the file itself, it opens the upload box.
- **Upload box:** drop the file into the Taisly box in the chat, or click to choose it.
- **Public link:** paste a link to a video file that anyone can download.

Your file is sent to Taisly at `app.taisly.com`. If the agent can run commands, it uploads the file you named with `curl`.

Videos must be vertical 9:16, 3 to 90 seconds long and up to 500 MB. Taisly does not generate media.

## Links

- Documentation: https://docs.taisly.com/docs/mcp
- Website: https://taisly.com/en/ai-agent-kit
- Privacy policy: https://taisly.com/privacy-policy
- Support: support@taisly.com

Taisly is not affiliated with or endorsed by TikTok, Instagram, YouTube, X or Facebook. Platform names are used only to describe supported destinations.

## License

MIT
