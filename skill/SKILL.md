---
name: imagegenkit
description: Generate or edit images with the local `imagegenkit` command (ImageGenKit). Use it whenever the user asks to create, generate, render, mock up or edit an image, or a task needs a raster image asset (photos, product shots, thumbnails, mockups, icons, illustrations, backgrounds, app/store assets, transparent PNGs, restyles, combining reference images), a layered SVG with editable text, or an image split into layers.
metadata:
  managed-by: ImageGenKit
  version: 1.4.0
---

# Images with `imagegenkit`

`imagegenkit` is installed at `~/.local/bin/imagegenkit` by the ImageGenKit app or its installer (on Windows also `imagegenkit.cmd`; it works from PowerShell, cmd and Git Bash). Providers, keys, defaults and which provider handles which task are the user's settings in ImageGenKit. Don't hardcode a provider unless the user names one.

## Pick the task

```bash
imagegenkit draft "PROMPT" -o out.jpg          # quick mockups, ideas, drafts (cheapest)
imagegenkit final "PROMPT" -o out.png          # final designs and final-level mockups
imagegenkit edit "PROMPT" -i in.png -o out.png # edit or refine an image (repeat -i to combine)
imagegenkit transparent "PROMPT" -o out.png    # transparent PNG: logo, sticker, cut-out
imagegenkit svg "PROMPT" -o design.svg         # layered SVG with editable text + design-preview.png
imagegenkit layered -i in.png -o parts.png     # split an image into PNG layers: parts-layer-1.png (background) ...
imagegenkit layered "PROMPT" -o parts.png      # or make a new picture as layers
```

**SVG and layers** work with a Codex subscription or Google Gemini (Nano Banana 3, about $0.03 at 1K, $0.05 at 2K, $0.11 at 4K per image or layer). Follow the user's provider settings. Use `svg` for editable vectors and text. Inspect the `-preview.png` and check paths and lettering before printing or cutting. Use `layered` for separate PNGs, stacked from layer 1 at the back. Say which parts to separate. Codex creates vector illustrations or splits one raster reference using estimated outlines and reconstructed backgrounds. Inspect the edges and hidden areas. Codex uses the built-in Mac renderer and needs `rsvg-convert` on PATH elsewhere.

Common options: `--aspect 16:9`, `-n 2`, `-i ref.png`, `-f prompt.txt`, `--dry-run`. Run `imagegenkit <task> -h` for more.
Only if the user asks for a specific provider: `imagegenkit openai|grok|codex|xai|gemini|local|<other> "PROMPT"` or `imagegenkit draft -p openai ...`.

**On this Mac / On this PC (`local`):** free open models that run on the user's computer (no key, nothing leaves it, slower: about a minute per image; on Windows it uses the graphics card through Vulkan). Use it when the user asks for local, private or free images. `imagegenkit local-models list` shows what's downloaded; `-m <id>` picks one (`z-image-turbo` for photos, `flux2-klein-4b` also edits with `-i`). Ask before downloading a model (`imagegenkit local-models add <id>`): they are several GB.

## Rules

- **Start of a session:** run `imagegenkit providers` once. If nothing is ready, ask the user to open ImageGenKit › Settings › Providers (on Windows: ImageGenKit in the Start menu, or `imagegenkit app`). **Never ask for API keys in chat, never print them, never write them to files.**
- **Lowest cost that fits.** Ideas and drafts use `draft`. Use `final` only for finished work. Use `-n 1`, and ask before making more than about 6 paid images at once.
- **Turning a draft into a final:** pass the draft with `-i` to `edit` or `final`.
- **Exact text, numbers or UI copy:** if it must be exact (charts, diagrams, real UI), build it in HTML/SVG instead.
- **Look before you report:** open the image and check spelling, hands and faces, logos, cropping and aspect. Fix it with `edit` if needed. Report the saved path and call it a generated draft.
- **Project assets:** write straight into the project's asset folder with a sensible name. Don't overwrite existing files unless asked. Existing outputs are never overwritten; imagegenkit adds `-2`, `-3` and so on.
- **Prompts:** 2–5 sentences of plain prose covering subject, setting, style, composition and light. Put required text in quotes. For edits, say what must stay unchanged.
- **Errors:** read the provider's message and adjust; don't retry blindly. A moderation block means stop and tell the user.
- **Monthly limits:** the user can set a spend or image limit in ImageGenKit. If imagegenkit says a limit is reached, tell the user and don't work around it (no `-p` to another provider, no raw API calls). Subscriptions (Grok, Codex) and local models keep working; task commands switch to them by themselves. `imagegenkit usage` shows this month's spend and limits.

## Output

Saved paths go to stdout, one per line. With no `-o`, files go to `~/Pictures/ImageGenKit/<date>/`. Every run is logged to `~/.config/imagegenkit/log.jsonl`, and the user sees usage, costs and everything generated in ImageGenKit. Reuse a prompt from the log when the user says "like last time".
