# ActCLI Theme Reference

This file captures the common ActCLI theme palettes so the Round Table project can align its “AI reality show” branding with the rest of the ecosystem while leaving room for more playful accents.  
Source reference: `ActCLI-Bench/src/actcli/shell/themes.tcss` and `ActCLI-Bench/docs/shell-framework.md`.

## Base Palettes

| Theme | Background | Header / Footer | Sidebar | Detail Panel | Brand / Title | Hint Text | Body Text |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ledger (F1) | `#1E2A3A` | `#0D639C` | `#213245` | `#1B2736` | `#66C2FF` | `#9FB7C8` | `#E0E0E0` |
| Analyst (F2) | `#282C34` | `#00A6A6` | `#22303A` | `#1F242B` | `#00D1D1` | `#C0C8CF` | `#F8F8F2` |
| Seminar (F3) | `#3C3C3C` | `#6A829B` | `#323232` | `#2C2C2C` | `#D4AC87` | `#D0D0D0` | `#F3F3F3` |

These palettes are deliberately conservative; they work well for CLI and TUI contexts and should be treated as the safe defaults when we hand Gemini overall brand direction.

## Round Table Spin

- Start from **Ledger** or **Analyst** as the base canvas for the web app shell (navigation, backgrounds, typography).  
- Introduce brighter “showtime” accents for call-to-action elements, such as `#F05A28` (buttons, live badge) and `#FFD166` (hover states, spotlight frames).  
- Keep typography legible for general audiences—pair one display font for headlines with a clean sans-serif body face.  
- Preserve the ActCLI mapping of brand/title colors so downstream CLI tools and documentation feel cohesive.  
- Allow Gemini room to explore subtle gradients, neon glows, or motion that fit the entertainment angle, as long as they harmonize with the base palette above.

## Usage Notes

- Expose the three core themes as tokens in the frontend design system (e.g., CSS variables or Tailwind config).  
- Document any new accent colors or gradients in this file so other ActCLI projects can reuse them.  
- When exporting assets back to the CLI (transcripts, PDFs, dashboard embeds), fall back to the base palette to maintain consistency across mediums.

