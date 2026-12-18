# Yahyo Skills

Design workflows for Claude Code and Codex by [@yahyosama_](https://instagram.com/yahyosama_).

## Hero Color Reveal

Turn one landing-page hero into three matched frames (`01-base`, `02-before`, `03-after`) and a tight 10-second voiceover script showing how a single accent color changes the whole screen.

### Examples

<p align="center">
  <img src="examples/assets/daymark.jpg" width="32%" alt="Daymark" />
  <img src="examples/assets/matcha.jpg" width="32%" alt="Matcha" />
  <img src="examples/assets/morning-crumb.jpg" width="32%" alt="Morning Crumb" />
</p>

See [examples/examples.md](examples/examples.md) for the exact hex codes and voiceover lines used for each.

### Install

**Claude Code:** Copy the `skills/hero-color-reveal` folder into `.claude/skills/` in your project (or `~/.claude/skills/` to use it everywhere).

**Codex:** Copy the `skills/hero-color-reveal` folder into `.agents/skills/` in your project.

### Use

Drop a screenshot or reference of your hero into your chat and run:

```text
/hero-color-reveal Use this hero as the base. Keep the layout, headline, and crop locked. Reveal [your accent color] only on [the object]. Give me the palette, 3 matched frames, and the short voiceover line.
```

*(In Codex, use `$hero-color-reveal` instead of `/`.)*
No install? Just paste the contents of `skills/hero-color-reveal/SKILL.md` into any chat with your hero screenshot.
