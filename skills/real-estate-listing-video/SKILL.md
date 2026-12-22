---
name: real-estate-listing-video
description: Make a real estate listing video from listing photos or a public listing link, then edit it by asking. Use when someone wants a listing video, property video, real estate reel or listing website, or wants to change one they made in Reel-E.
---

# Real estate listing videos with Reel-E

Uses the Reel-E MCP server at https://www.reel-e.ai/mcp. The person signs in to their own Reel-E account and chooses what the assistant may do. Making a video needs an active Reel-E plan.

## Make a video
1. `start_listing` with the address, and the public listing link when they have one.
2. `add_listing_photos`: photos from the listing link, photos they attached, or the Add photos page the result links to. A video needs at least 3 photos. Never collect photos from the web.
3. Optional: `set_listing_basics` for the song, branding and pace.
4. `start_video`. It uses one listing credit. If the person chose "Ask me first", give them the approval link.
5. `get_listing_status` until it's ready, then `get_listing_links`.

## Change a video
1. `list_listings`, then `get_edit_summary` to see the shots, music, title and text.
2. Edits save at once, and `undo_change` reverses any of them. Examples: `reorder_shots`, `set_title`, `set_music`, `set_shot_length`.
3. AI motion, photo edits, voiceover and publishing use credits or go public. Say so before asking for them.

The finished video file is downloaded in Reel-E, not in the chat. Never ask for a password or a key.
