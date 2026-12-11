# Cloudinary Plugin

A coding agent plugin that brings Cloudinary's media management capabilities directly into your coding workflow. It connects your AI coding agent to Cloudinary's MCP servers and provides a documentation skill so you can get accurate, up-to-date answers about Cloudinary APIs without leaving your editor.

## What's Included

### MCP Servers (`mcp.json`)

Six Cloudinary MCP servers are pre-configured:

| Server | Description |
|---|---|
| `cloudinary-asset-mgmt` | Upload, manage, and transform media assets |
| `cloudinary-env-config` | Configure your Cloudinary environment settings |
| `cloudinary-smd` | Work with structured metadata on assets |
| `cloudinary-analysis` | Analyze images and videos with AI |
| `cloudinary-video` | Stream live video, generate video from images, and get visual transcripts |
| `cloudinary-mediaflows` | Build and run automated media workflows |

> **Auth:** The first five servers use OAuth2 — you'll be prompted to log in with your Cloudinary account on first use via Cursor or Claude. The `cloudinary-mediaflows` server requires your Cloudinary credentials (`cloud_name`, `api_key`, `api_secret`) to be set in the headers in `mcp.json`.

### Skills

Six skills are included to give the agent deep Cloudinary knowledge:

| Skill | Directory | Description |
|---|---|---|
| **cloudinary-docs** | `skills/cloudinary-docs/` | Answers Cloudinary questions by fetching live documentation from `cloudinary.com/documentation/llms.txt`, ensuring accurate and up-to-date responses with real code examples. |
| **cloudinary-transformations** | `skills/cloudinary-transformations/` | Creates and debugs Cloudinary transformation URLs from natural language. Covers resize/crop, generative AI effects, video transformations, overlays, named transformations, and cost optimization — with a built-in validation checklist and debugging guide. |
| **cloudinary-upload** | `skills/cloudinary-upload/` | Reference for uploading assets to Cloudinary — signed and unsigned uploads, upload presets, transformations on upload, naming and folders, large files, remote uploads, signature generation, and debugging upload failures. |
| **cloudinary-video** | `skills/cloudinary-video/` | Guides building video experiences with the Cloudinary Video Player — adaptive vs. progressive delivery, plus generating captions, chapters, and titles for video. |
| **cloudinary-storefront** | `skills/cloudinary-storefront/` | End-to-end recipe for storefront and e-commerce product pages — product listing pages with fast, consistent thumbnails, and product detail pages with images, video, 360 spin sets, and 3D models in the Product Gallery widget, including a script to preview the widget on an existing store page. |
| **claimable-cloud** | `skills/claimable-cloud/` | Provisions a working Cloudinary cloud with a single command and no signup (a Claimable Cloud) when no credentials are available — claimable by email within 24 hours to keep as a permanent free account. |

## Getting Started

1. Install this plugin in Cursor/Claude Code.
2. On first use, approve the OAuth login prompt for the MCP servers. For `cloudinary-mediaflows`, add your credentials to its headers in `mcp.json`. No Cloudinary account yet? Just ask the agent to set one up — the **claimable-cloud** skill provisions a free working cloud with no signup (claim it by email within 24 hours to keep it).
3. Ask your agent anything about Cloudinary — uploads, transformations, metadata, analysis, and more. The agent will automatically use the right skill and MCP server for the job.

## Updating skills

Most skills here are copies of the ones in [cloudinary-devs/skills](https://github.com/cloudinary-devs/skills). `skills.lock.json` records them, with the version, commit, and tree each one was copied from. Never edit a synced skill in this repo: change it in the skills repo, and the sync brings it here.

The [Sync skills workflow](.github/workflows/sync-skills.yml) checks the skills repo's `main` twice a day on weekdays, and opens a PR here with the updated skills, lock file, and plugin version when a synced skill changed. You can also start it from the Actions tab. To run the sync locally:

```bash
node scripts/sync-skills.mjs --ref main
```

The script rewrites `install_source=skillspack` to `install_source=plugin`, and turns each skill's version-check block into the plugin one, which tells users to update the plugin rather than run `npx skills`. Skills with `"source": "plugin-local"` live only in this repo.

To add a skill to the plugin, set `metadata.plugin: true` in its `SKILL.md` frontmatter in the skills repo. The next sync adds it here, with a lock entry. To stop syncing a skill, remove its lock entry and its directory here by hand.

CI runs `node scripts/sync-skills.mjs --check` on every PR. The checks don't start by themselves on a PR the sync workflow opened, so the workflow starts them on the PR branch each time it updates it. The check fails if the three manifests disagree on the version, a synced skill differs from its source commit, or skills change without a plugin version bump. Merging a version bump to `main` tags the release as `v<version>`.
