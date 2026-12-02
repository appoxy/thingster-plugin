# Thingster Plugin for Antigravity

Connect [Antigravity](https://antigravity.google) to [Thingster](https://thingster.app) via its native hosted Model Context Protocol (MCP) server (`https://thingster.app/mcp`). Draft, schedule, and publish posts, attach images/video/audio, search spaces, and follow discussion threads directly from your agent.

## Setup

1. Create an API key in [Thingster Account Settings → API Keys](https://thingster.app/settings#mcp).
2. Install the plugin:
   ```bash
   agy plugin install https://github.com/appoxy/thingster-plugin
   ```
3. Enable **Thingster** in **Customizations > Installed** (or `/plugin` in the CLI) and enter your `THINGSTER_API_KEY` when prompted.

## What's Included

- **MCP Server (`thingster`)**: Connects over Streamable HTTP to `https://thingster.app/mcp` with user-prompted Bearer API key authentication (compatible with local surfaces and Remote Agents).
- **Skill (`thingster`)**: Teaches the agent Thingster publishing workflows, org/space discovery, scheduling, and zero-base64 local media uploads.

### Available MCP Tools

| Tool | Description |
| --- | --- |
| `createThing` | Publish a new post, story, note, draft, scheduled post, or thread reply (with optional media) |
| `updateThing` | Edit an existing post, draft, or scheduled post (content, tags, space, visibility, schedule, media) |
| `uploadMedia` | Stage or upload images, videos, or audio files for posts |
| `getThing` | Retrieve a post's details, author, stats, and content |
| `getThread` | Retrieve a root post and all discussion replies |
| `listThings` | List recent or scheduled posts filtered by org, space, or query |
| `search` | Search posts, spaces, and organizations |
| `getFeed` | Fetch your personalized activity feed |
| `getFeaturedThings` | Get top featured/boosted stories |
| `getTrendingThings` | Get top trending stories ranked by likes |
| `listOrgs` | List organizations you belong to |
| `listSpaces` | List spaces in an organization |
| `likeThing` | Like or unlike a post |
| `deleteThing` | Delete a post or story |

### MCP Resources

- `thingster://feed` — Your activity feed
- `thingster://featured` — Top featured stories
- `thingster://trending` — Top trending stories
- `thingster://things/recent` — Recent public posts

## Example Prompts

- *"Show me trending and featured stories on Thingster."*
- *"List my Thingster organizations and spaces."*
- *"Draft a Thingster post summarizing our latest release notes and save it as a draft."*
- *"Upload `./screenshot.png` and publish a post to my primary space."*

## Documentation

Full MCP server documentation is available at [thingster.app/docs/mcp](https://thingster.app/docs/mcp).
