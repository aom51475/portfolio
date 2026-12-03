# Canva poster preferences

How the owner of this repo likes Canva posters made. Follow these whenever asked for a poster or other Canva design.

## Hard rules
- Never use Canva's AI tools (generate-design, generate-image, etc.). Build everything manually with edit-design: shapes, text, uploaded photos.
- Ask when anything is unclear before starting. The owner's words: "ไม่เข้าใจให้ถาม".
- Show a preview and get explicit approval before saving (commit) the design.
- Type people's names, classes and numbers exactly as the owner writes them.
- Every new poster must be a brand-new design with new photos. It must not resemble earlier posters, even on the same topic.
- Never commit or push files containing real names or student details without explicit approval.

## Design taste
- Do not split information into boxes, cards or grid cells. The owner dislikes that.
- Prefer a flowing, storytelling layout. Two that were liked:
  - a narrative flow (sky → flag → soil)
  - a gold timeline on navy (#0E1A3A) that zigzags, with photos alternating sides
- Use real photos of the actual works, places and projects behind each topic, not only decoration. The owner asked for more of these.
- Photos come from Wikimedia Commons with free licences. Credit every photo in small text at the bottom.
- Look: elegant, high contrast, gold accents, a framed portrait, photo frames with slight rotation (±2°).

## Output
- Size: A4 (794×1123).
- Deliver an A4 PDF plus a PNG at width 2480, saved in `poster/`. Send both to the owner along with the Canva edit and view links.

## Technical notes (Canva edit-design)
- Shapes have a minimum height of 8px. For a thin line or small dot, use a viewBox of height 8 and draw the shape centred inside it.
- add_text defaults to 16px black, so always follow it with format_text.
- Upload images one at a time. Parallel uploads fail. Use literal commas and parentheses in Wikimedia URLs.
- Check the thumbnail after every batch for overlaps, especially text near rotated photo frames.
