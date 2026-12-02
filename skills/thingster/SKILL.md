---
name: thingster
description: >-
  Read, search, draft, schedule, publish, and manage posts, media, spaces,
  and threads on Thingster using the Thingster MCP server. Use when the user
  wants to post to Thingster, check their Thingster feed or trending stories,
  upload images/videos/audio to a post, reply to a thread, or manage drafts
  and scheduled posts.
---

# Thingster

Use the bundled `thingster` MCP server tools to interact with Thingster (`https://thingster.app`).

## Discovering Organizations & Spaces

Before publishing to a specific organization or space, resolve IDs first rather than guessing:

1. Call `listOrgs` to list the user's organizations.
2. Call `listSpaces` (optionally passing `orgId`) to find the target `spaceId`.
3. If the user does not specify an organization or space, omit `orgId` and `spaceId` to use their default space, or confirm before publishing publicly.

## Creating, Drafting, Scheduling & Editing Posts

- **Publish or draft**: Call `createThing` with `body` (supports Markdown and fenced Mermaid diagrams) and optional `title`, `tags`, `orgId`, `spaceId`, and `visibility` (`"public"`, `"unlisted"`, `"private"`, or `"draft"`).
- **Save as draft**: Pass `visibility: "draft"` or `draft: true` when the user wants to review before publishing.
- **Schedule for later**: Pass `scheduledAt` as a future ISO-8601 UTC timestamp (e.g. `"2026-10-20T14:00:00Z"`).
- **Reply to a thread**: Pass `parentId` (thing ID or full `https://thingster.app/things/...` URL) to `createThing`.
- **Edit or publish a draft/scheduled post**: Call `updateThing` with `urlOrId` and the fields to update (`title`, `body`, `tags`, `visibility`, `spaceId`, `scheduledAt`, `publishNow: true`, `media`, `uploadIds`, `removeMediaIndices`, or `clearMedia`).
- **Delete**: Confirm with the user before calling `deleteThing` unless they explicitly requested deletion.

## Uploading Media

Thingster supports images (`png`, `jpg`, `jpeg`, `gif`, `webp`, `avif`, `apng`, `svg`), videos (`mp4`, `webm`), and audio (`mp3`, `m4a`, automatically queued for transcription). Limits are 100 MB on Free and 2 GB on Thingster Plus.

1. **Local files (preferred — avoids base64 token overhead):**
   - Call `uploadMedia` with `filename` and `contentType` (plus `size` in bytes — required for files over 100 MB on Thingster Plus) to obtain an `uploadId` and pre-authorized `uploadUrl`.
   - Upload the file bytes via HTTP `PUT`:
     ```bash
     curl -f -X PUT "<uploadUrl>" -H "Content-Type: <contentType>" --upload-file "<local-file-path>"
     ```
   - Attach it by passing `uploadIds: ["<uploadId>"]` (or `media: [{ "uploadId": "<uploadId>" }]`) to `createThing` or `updateThing`, or pass `thingId` directly to `uploadMedia` to attach to an existing post.
2. **Remote URLs:** Pass `media: [{ "url": "https://example.com/image.png" }]` directly to `createThing` or `updateThing`.
3. **Small inline graphics (e.g. SVGs):** Pass `media: [{ "filename": "chart.svg", "base64": "..." }]`.

## Reading, Searching & Curating

- **Feed & discovery:** Use `getFeed`, `getFeaturedThings`, `getTrendingThings`, `listThings`, and `search` (`query`, `type`, `spaceId`, `orgId`, `tag`, `sort`, `limit`).
- **Posts & discussions:** Use `getThing` for a single post or `getThread` to fetch a root post and all replies. Both accept a thing ID or a full Thingster URL in `urlOrId`.
- **Likes:** Use `likeThing` with `urlOrId` and `like: true` (or `false` to unlike).
