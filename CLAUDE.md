# mrcomiskey.com homepage

Single static page (`index.html`, vanilla HTML/CSS/JS). Deployed by Vercel from `main`; pushing to main goes live. No backend and no student data, ever.

## Adding or editing an app box
- Everything is in the `ITEMS` array in `index.html`. App entry: `{name, desc, topics, color}`.
- Link, screenshot, video, and logo are derived from `name`: `https://<name>.mrcomiskey.com`, `media/<Name>.jpg`, `media/<Name>.mp4`, `media/<Name>-logo.png` (case-exact). Override any with `url`, `image`, `video`, `logo` (e.g. Project Launcher uses the Launcher files and URL).
- Link boxes: `type: "link"` with `title, url, desc, topics, source, image`.
- Topics (filter order): Mixing, Music Production, Live Sound, Sound Recording, Music Listening.
- Order of boxes = order in `ITEMS`.
- `focus` sets which part of a cropped picture to keep (default `"left top"`). Pictures within 25% of the box shape (`STRETCH_LIMIT`) are stretched instead of cropped.
- A missing logo, screenshot, or video is skipped silently.

## Look and behavior
- Dark "mixing desk" theme; Outfit for text, Permanent Marker for the header title and tape titles.
- Header: title on a strip of board tape over a muted LED meter wall (canvas `#leds`, colors in the `LED` constant). The LEDs jump on load, app preview, or topic pick, then stop. The user wants the muted colors, not bright ones. Topic tags should not be emphasized.
- Every font used must be in the Google Fonts `<link>`.
- Desktop: hover previews, click launches. Touch: first tap previews and shows Launch. Escape closes.
- Title tape sits at the bottom of each box and hops to the top while previewed. Screenshots are dimmed at rest.
- On the 4-across layout, a short last row stretches to fill the width (`layoutRows`). Phone boxes are square.
- Logos are centered, full color, with a raised badge look, and fade out when a box is active.
- Keep it light for Chromebooks (screenshots ~1200px wide max).

## Open items
- Ideas offered, not decided: an always-visible one-line description on each box; hosting the two fonts in the repo instead of Google Fonts; LEDs that move differently for each app.
- The `header-ideas` branch holds the rejected header versions and can be deleted.
- AudioQuest has no logo yet (its repo has no icon): add `media/AudioQuest-logo.png`. The user wants to come back to this.
- Resolved: AudioQuest's "Student Full Name" field is now "Student Name" (name field is fine data-wise per the user).
- Commit messages end with the Co-Authored-By and Claude-Session lines.
