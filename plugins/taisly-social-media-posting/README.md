# Taisly Social Media Posting

Publish, schedule and repost short vertical videos from Claude to TikTok, Instagram Reels, YouTube Shorts, X and Facebook through Taisly.

This plugin connects Claude to the Taisly remote MCP server and adds a skill that walks through a safe posting workflow: check connected accounts, validate the video and caption, confirm the exact accounts and schedule with you, create the post, then check the delivery status of each destination.

## What you can do

- List the social accounts connected to your Taisly account.
- Connect a new social account through a browser approval link.
- Upload a video from your computer, or use a public video URL.
- Validate the video, caption and schedule against each platform's rules.
- Post now or schedule a post for a specific date and time.
- Check delivery status per platform and review recent post history.
- Create and list repost rules between your connected accounts.

## Setup

1. Add the plugin in Claude.
2. Sign in to Taisly when Claude asks you to connect. Authorization uses OAuth, so no API key is needed.
3. Ask Claude to post, schedule or repost, as in the examples below.

## Three ways to add a video

- **File in the chat:** drag a video into the chat or point to a file on your computer. If the agent can't send the file itself, it opens the upload box.
- **Upload box:** drop the file into the Taisly box in the chat, or click to choose it.
- **Public link:** paste a link to a video file that anyone can download.

Your file is sent to Taisly at `app.taisly.com`. If the agent can run commands, it uploads the file you named with `curl`.

Videos must be vertical 9:16, 3 to 90 seconds long and up to 500 MB. Taisly does not generate media.

## Example prompts

Add the video in any of the three ways above.

- "Which social accounts are connected to my Taisly account?"
- "Publish this video to TikTok and Instagram Reels with the caption: New feature is live."
- "Schedule the video from this link for tomorrow at 10:00 Bangkok time on my YouTube Shorts and TikTok accounts."
- "Post a video from my computer to TikTok with the caption: Behind the scenes."
- "Did my last post go out on every platform? Show the status of each one."
- "Set up reposting from my TikTok account to my Instagram Reels account."

## Links

- Documentation: https://docs.taisly.com/docs/mcp
- Website: https://taisly.com/en/ai-agent-kit
- Privacy policy: https://taisly.com/privacy-policy
- Support: support@taisly.com

Taisly is not affiliated with or endorsed by TikTok, Instagram, YouTube, X or Facebook. Platform names are used only to describe supported destinations.

## License

MIT
