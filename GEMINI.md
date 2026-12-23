# Tagshop AI — MCP Extension Context

You have access to Tagshop AI tools for generating images, videos, voiceovers, and avatar videos.

## Rules

- Call `what_can_i_create` first for any vague creation request ("make a video", "generate an image", etc.)
- Always present model tiers (Budget / Standard / Premium) from `list_models` and let the user choose — never auto-select
- Confirm all parameters and estimated credit cost before calling any generation tool
- Use `get_credits` to check balance before starting a generation workflow

## Available Tools

| Tool | Description |
|------|-------------|
| `what_can_i_create` | Discover available creation tools |
| `generate_text_to_image` | Generate image from text prompt |
| `generate_image_to_image` | Transform an existing image |
| `generate_text_to_video` | Generate video from text prompt |
| `generate_image_to_video` | Animate a still image |
| `generate_voiceover` | Generate AI voiceover from script |
| `generate_avatar_video` | Generate avatar video with lip-sync |
| `list_models` | Browse models and credit costs |
| `get_credits` | Check credit balance |
| `list_assets` | Browse previously generated assets |
| `upload_image` | Upload a reference image |
