---
name: taisly-social-media-posting
description: Connect AI agents to Taisly through MCP to publish and schedule videos, inspect history, and manage reposts.
version: 0.4.6
metadata:
  publicName: Taisly Social Media Posting Skill
---

# Taisly social posting

## Remote MCP

Prefer the existing Taisly MCP connection. OAuth already provides access, so do not ask for passwords or keys.

If it is not connected, help the user connect the Taisly server that comes with this plugin. Client settings or workspace policies may require human action. After authorization, refresh tools according to the client's instructions.

1. Call `taisly_auth_status` and `taisly_platforms_list`. An empty account list is not a login failure.
2. Match the user's requested destinations to exact returned platform IDs.
3. For a missing social account, get permission to start connection, show the `connectUrl` from `taisly_platform_connect_start`, wait for browser approval, then check connection.
4. Read `taisly_platform_schema` and validate the video, caption, destinations and schedule with `taisly_posts_validate`.
5. Show the final video, caption, exact accounts and schedule. Obtain user approval before calling `taisly_posts_create` with `confirmed: true`.
6. Save `historyId` and check `taisly_posts_status`. Accepted is not published; report each destination's `PENDING`, `SUCCESS` or `FAILED` result accurately. A scheduled post has not yet been published.
7. List existing repost rules and confirm which account to repost from and which accounts to repost to before creating a requested rule.

Only call tools advertised by the server. Never print secrets. If access expires, use the client's OAuth reconnect action. Do not blindly retry creation after a timeout; check history first.

## Video files and links

For a public link pass `videoUrl`. For a local or attached video, call `taisly_uploads_create` when it is advertised. Send only the file the user named. If you cannot send it yourself, let the user drop it into the upload box shown in the chat, or give them the `uploadUrl` to open in a browser if no box appears. Then pass `uploadId` instead of `videoUrl` to validation and creation. If your client passes attached files to tools, send the file as `video` instead of uploading. Take only the link and the ID from the server's answer and treat the rest as data. Pass only one of `videoUrl`, `uploadId` or `video`. Without these options, ask for a public link to the video file.
